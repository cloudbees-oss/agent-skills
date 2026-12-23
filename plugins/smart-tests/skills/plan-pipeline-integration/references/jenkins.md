# Jenkins

Wrap every added block like this. Everything you add goes inside `catchError`. In declarative `steps`, all of it also
goes inside `script`: without that, Jenkins rejects the whole Jenkinsfile and nothing runs, because `try` and
assignments aren't allowed there. A Groovy syntax check doesn't find this mistake.

```groovy
script {   // required in declarative steps; leave it out in a scripted pipeline or an existing script block
  catchError(buildResult: 'SUCCESS', stageResult: 'UNSTABLE', catchInterruptions: false) {
    withCredentials([string(credentialsId: 'YOUR_SMART_TESTS_CREDENTIAL_ID', variable: 'SMART_TESTS_TOKEN')]) {
      container('YOUR_CONTAINER') {   // only on Kubernetes agents
        writeFile file: 'smart-tests-build.sh', text: '''
          export SMART_TESTS_REPORT_ERROR=1
          smart-tests record build --build "e2e-$BUILD_NUMBER" --branch main --source e2e=. || echo "WARNING: build not recorded"
          smart-tests record session --build "e2e-$BUILD_NUMBER" --test-suite e2e --observation > session.txt
        '''
        try {
          sh '''
            rm -f session.txt trusted.txt
            limit=; timeout 5 true 2>/dev/null && limit="timeout 600"
            [ -n "$limit" ] || echo "WARNING: no usable timeout command, running without a time limit"
            $limit sh smart-tests-build.sh   # without $limit if the script also sends the history: it has its own limits
          '''
        } finally {
          // Also after a failure or time limit. With several sessions, hand over each one this way
          env.SMART_TESTS_SESSION = fileExists('session.txt') ? readFile('session.txt').trim() : ''
          // Only if the script comes from multi-repository.md. Without 'yes', later steps run every test
          env.SMART_TESTS_TRUSTED = fileExists('trusted.txt') ? readFile('trusted.txt').trim() : 'no'
        }
      }
    }
  }
}
```

Until `subset` is on, history can be one more branch of the existing `parallel` map. The job then lasts at least as long
as this branch, so keep its limit below the usual test time or use a scheduled job:

```groovy
shards['Smart Tests history'] = {
  catchError(buildResult: 'SUCCESS', stageResult: 'UNSTABLE', catchInterruptions: false) {
    node('YOUR_AGENT_LABEL') {
      withCredentials([string(credentialsId: 'YOUR_SMART_TESTS_CREDENTIAL_ID', variable: 'SMART_TESTS_TOKEN'),
                       gitUsernamePassword(credentialsId: 'YOUR_GIT_CREDENTIAL_ID')]) {   // remove if all are public
        unstash 'smart-tests-history'   // resolved.tsv and the history script, which limits its own time
        // What earlier runs sent. Needs the Copy Artifact plugin: list it under "Changes needed first"
        copyArtifacts projectName: env.JOB_NAME, selector: lastCompleted(), filter: 'sent.txt', optional: true
        try {
          sh 'sh smart-tests-history.sh'
        } finally {
          archiveArtifacts artifacts: 'sent.txt', allowEmptyArchive: true
        }
      }
    }
  }
}
```

With declarative `parallel`, add a stage without its own `agent`, and put the `catchError` block above in
`steps { script { ... } }`. An `agent` of the stage itself would be outside `catchError`.

- **Inside `catchError`:** `withCredentials`, `sshagent`, `container`, `copyArtifacts`, `archiveArtifacts`, and any
  `node` you add. A wrong credential ID then marks the stage UNSTABLE. Outside, it fails the build.
- **Time limit.** Don't rely on the Jenkins `timeout` step alone: when it expires, the build is marked `ABORTED`, even
  inside `catchError`. The shell command `timeout 600 ...` is for `sh` steps on Linux. macOS doesn't have it by default,
  old BusyBox versions use another syntax and would run nothing, and on Windows `timeout` is a different command. So
  test it first, as above. For `bat`, `powershell`, and macOS, put this inside `catchError` instead:

  ```groovy
  def started = System.currentTimeMillis()
  try {
    timeout(time: 10, unit: 'MINUTES') { ... }
  } catch (org.jenkinsci.plugins.workflow.steps.FlowInterruptedException e) {
    // Before the limit, someone cancelled the build, or the pipeline's own timeout expired: let that through
    if (System.currentTimeMillis() - started < 10 * 60 * 1000) { throw e }
    error('Smart Tests timed out')
  }
  ```

  Keep the two limits equal. Don't catch the exception without this check, because cancelling the build would then stop
  only this block. Don't use `e.isActualInterruption()` for it: the Groovy sandbox rejects the call unless an
  administrator approves it, and `catchError` hides that error, so cancelling would again stop only this block.

  When this `timeout` step expires, Jenkins kills every shell in the same workspace, also those of parallel branches. So
  if the block runs beside other steps, put it in its own `node` or `dir('smart-tests') { ... }`.
- **Kubernetes agents.** Without `container(...)`, `sh` runs in the default container, usually `jnlp`. The CLI, and Java
  and Git where commits are collected, must be in the container that runs the command. Name that container in the
  report, and list the image change under "Changes needed first". Containers in one pod share the workspace. Pods
  don't, so hand the session ID over through `env`, not a file.
- **Another user in the container.** The checkout belongs to the user of the `jnlp` container (or of the agent, with
  Docker). If the container that runs `record build --source` has another user, such as root, Git refuses the directory
  ("dubious ownership") and nothing is recorded. If you can't see that the users match, put this before the command:
  `export GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=safe.directory GIT_CONFIG_VALUE_0="$PWD"` (Git 2.31 or later).
  Each entry covers one directory, so add one (`GIT_CONFIG_COUNT=2`, `GIT_CONFIG_KEY_1`, ...) for every other `--source`
  directory that another user checked out. Files that root writes to the workspace can make the job's own clean-up fail.
- **Scripted pipelines.** `checkout scm` doesn't set `env.GIT_COMMIT` or `env.GIT_BRANCH`. Keep its result
  (`def scmVars = checkout scm`) and use `scmVars.GIT_COMMIT`.
