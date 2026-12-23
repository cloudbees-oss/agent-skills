---
name: plan-pipeline-integration
description: Use when deciding where to put Smart Tests CLI commands (record build, record deployment, record session, subset, record tests) in build, deploy, and test pipelines and which options to use, before any commands exist. Especially for complex setups - many repositories or modules assembled into one artifact, prebuilt libraries or add-ons, builds and tests in separate CI and CD systems, shared test environments, or microservices - and when choosing between --source, --component, --include-environment, and --commit. To check commands that are already in a pipeline, use review-ci-integration instead.
compatibility: Targets smart-tests CLI v2.7 or later. Works by reading pipeline files; no Smart Tests account or token is needed. The CLI is optional, for checking --help.
metadata:
  author: CloudBees
---

# Plan Pipeline Integration

## Overview

Smart Tests selects tests from what changed in the software under test. A **build** is how you tell it what that
software is: a name plus the Git commits that went into it. Recording builds is the hard part of most
integrations, because the commits are known in one pipeline and the tests run in another.

**Core idea: start at the tests and trace backwards.** Ask "what exactly is installed when these tests run, and
which pipeline knows the commits in each piece?" Record each piece in the pipeline that knows its commits, then
join the pieces in one build just before the tests.

The output is one Markdown report that the user can share outside their company. This skill reads pipeline files
and does not change them.

## Step 1: Find the pipelines

Look at **build, deploy (CD), and test** pipelines. Deployment is often in a different system or repository from
CI, such as Argo CD, Spinnaker, GitLab, a separate Jenkins, or a script someone runs by hand.

- With many modules, group pipeline files that are the same apart from the module name, read one per group, and read
  every file that differs. The exception is often a module that is built or versioned differently.
- Follow shared libraries, templates, and helper scripts. The real steps may not be in the pipeline file.
- Source code is not needed. Pipeline files, repository lists, and version or lock files are enough.

Ask the user, in one message, about pipelines and scripts you can't see. If they can't answer now, continue and
list each gap under "Open questions". Never invent a pipeline.

## Step 2: Trace back from each test job

For each test job that runs against the assembled or deployed software, write down:

1. **What is installed** when the tests run: every artifact, add-on, and service, the base platform or framework they
   run on (especially a fork), separately released test tools, and the test code itself. Each one ends up in the
   report, either recorded or left out with a reason.
2. **Who installs it:** the test job itself, or a separate deployment to a shared environment.
3. **How the version is chosen:** a parameter, a version file, "latest", or whatever is already deployed.
4. **Which pipeline built it,** and whether that pipeline has the source checked out.
5. **Whether its commit can be found without its pipeline.** Look for commit hashes in artifact manifests, image
   labels, and version strings, for release tags named after the version, and for existing tools that map versions to
   commits. Search the assembling and deployment repositories, including their build tools, scripts, and READMEs, for
   words like `Implementation-Build`, `revision`, `git clone`, and `git tag`. Do this before asking the user.
   Once you find a way that works, try it on every piece, including the base platform and test tools.
6. **Whether all parallel jobs test the same set of versions.**

Unit tests inside a module's own pipeline are a separate, simpler integration: one repository, one `--source`. Leave
them out unless the user asks or they are the only tests, and say so in the report.

## Step 3: Choose how to record each piece

| What you know about the piece | Where | What to use |
|---|---|---|
| Its source is checked out in the job that builds the tested artifact | That build job | `record build` with one `--source NAME=DIR` per repository, including the one that holds the build scripts and version files |
| It was built elsewhere, but its repository and commit can be read from the artifact, version, or tag | The job that assembles or tests it | One `record build --no-commit-collection` with a `--commit NAME=HASH` per repository, referred to with `--component`. Plus `record commit` for the history (see "Commit history" in Step 5) |
| It was built elsewhere, its version is known, but its commit can't be read | Its own pipeline records a build. The consuming job refers to it | `--component NAME=BUILD` |
| It is deployed separately to a long-lived shared environment | **The CD pipeline records the deployment.** The build is recorded by the CD job too if the commit can be read from the version, tag, or image, otherwise by the piece's own pipeline. The test job reads the environment | `record deployment`, then `record build --include-environment ENV` |
| It holds deployment configuration or version pins for a shared environment | The CD job, after a complete successful deploy | `record build` and `record deployment` for that repository, as a service of its own. If it holds only pipeline code, it may be left out, but say so |
| No repository or commit can be found | Nowhere | Leave it out and say so. If one file pins many versions, Smart Tests sees only that this file changed, not which piece did. Being pinned in a recorded file, or being open source, is not a reason to leave out a piece whose commit can be read. If you only infer "third-party" from a name or a missing pipeline, mark it assumed and ask |

Then add one **combined build** per distinct set of versions, recorded once before the tests start. It includes
the test repository through `--source`, plus the components or the environment. If all parallel shards test the
same set, they share one combined build. If different jobs install different versions, each set needs its own.

Rules of thumb:

- **Prefer the fewest pipelines to change.** With more than about ten component repositories, look hard for a way to
  read their commits in the job that assembles them. Ask for `record build` in every component pipeline only if those
  pipelines share a template that can be changed once, or the commit can't be found.
- **Bulk deploys** (Helmfile, Argo CD app-of-apps, umbrella charts): after each deploy, record a deployment for every
  service with recorded builds, not only the ones that changed. Repeating it is harmless, and it fills gaps left by
  earlier failures. Read the versions from what is really running, such as `helm list`, not from a diff or the file of
  desired versions, because an install may have failed. Compare the number recorded with the number expected.
  With several regions or clusters, record only the one the tests reach, and apply the same condition to the
  deployment repository, using the commit that was deployed, not the branch tip afterwards.
- Record in the pipeline that assembles the artifact. A module pipeline that publishes nothing used downstream
  doesn't need `record build`.
- For environments created fresh for each run, use `--component`. `record deployment` is for environments that
  outlive a test run.

### Example

Repositories `app` and `lib` are compiled into a versioned zip. A `chat` add-on is released on its own. End-to-end
tests install both on a fresh instance. CD also installs both on a shared `staging` environment.

```sh
export SMART_TESTS_REPORT_ERROR=1   # in every job: makes failures visible, see Step 5

# Build pipeline of the add-on, after checkout
smart-tests record build --build "chat-$VERSION" --branch "$BRANCH" --source chat=. \
  || echo "WARNING: Smart Tests build not recorded"

# Build pipeline of the zip, after checkout
smart-tests record build --build "suite-$VERSION-$BUILD_NUMBER" --branch "$BRANCH" \
  --source assembly=. --source app=src/app --source lib=src/lib \
  || echo "WARNING: Smart Tests build not recorded"

# CD pipeline, after each successful install, in a step that is allowed to fail
case "$PACKAGE" in suite|chat) ;; *) exit 0 ;; esac   # only packages with recorded builds
smart-tests record deployment --environment staging --service "$PACKAGE" --build "$PACKAGE_BUILD_NAME" 2>&1 \
  | tee deployment.log
grep -q "now points to build" deployment.log

# End-to-end tests, once, before the shards start
smart-tests record build --build "e2e-$BUILD_NUMBER" --branch "$BRANCH" --source e2e=. \
  --component "suite=$SUITE_BUILD_NAME" --component "chat=chat-$CHAT_VERSION" \
  || echo "WARNING: Smart Tests build not recorded"
smart-tests record session --build "e2e-$BUILD_NUMBER" --test-suite e2e --flavor "jdk=$JDK" --observation > session.txt \
  || : > session.txt

# In every shard, even when tests fail, before any step that deletes the reports. If the existing
# result publishing can throw, make sure that it can't skip this, and the other way round
[ ! -s session.txt ] || smart-tests record tests maven --session @session.txt target/surefire-reports/TEST-*.xml \
  || echo "WARNING: Smart Tests results not recorded"

# Tests on staging: the versions come from the deployments recorded by CD.
# Then record session and record tests as above.
smart-tests record build --build "staging-$BUILD_NUMBER" --branch "$BRANCH" --source e2e=. \
  --include-environment staging \
  || echo "WARNING: Smart Tests build not recorded"
```

If the assembling job can read each piece's commit from its artifact, no component pipeline has to change:

```sh
# In the assembling or testing job. pieces.tsv has one "NAME VERSION REPOSITORY_URL" line per repository.
# Here, each version is a Git tag. Replace the lookup if the hash comes from a manifest or an existing tool.
set --
while read -r name version url; do
  [ -n "$name" ] || continue
  hash=$(git ls-remote "$url" "refs/tags/$version" "refs/tags/$version^{}" < /dev/null | tail -n 1 | cut -f1)
  if [ -n "$hash" ]; then set -- "$@" --commit "$name=$hash"; else echo "WARNING: no commit for $name $version"; fi
done < pieces.tsv
# Without any --commit, the CLI would record the current directory instead
[ $# -gt 0 ] && smart-tests record build --build "pieces-$BUILD_NUMBER" --branch "$BRANCH" --no-commit-collection "$@" \
  || echo "WARNING: Smart Tests build not recorded"
# then add to the combined build: --component "pieces=pieces-$BUILD_NUMBER"

# History of the pieces whose version changed. changed.tsv has "NAME FULL_COMMIT_HASH REPOSITORY_URL" lines.
# The checkout matters: only commits reachable from HEAD are sent, and a release may not be on the default branch
export SMART_TESTS_REPORT_ERROR=1 GIT_TERMINAL_PROMPT=0   # fail instead of waiting for a password
limit=; timeout 5 true 2>/dev/null && limit="timeout 300"
end=$(($(date +%s) + 1800))
while read -r name hash url; do
  [ -n "$name" ] || continue
  [ "$(date +%s)" -lt "$end" ] || { echo "WARNING: out of time, the rest must be sent in the next run"; break; }
  dir=$(mktemp -d)
  $limit git clone --quiet "$url" "$dir" < /dev/null \
    && git -C "$dir" checkout --quiet "$hash" \
    && $limit smart-tests record commit --name "$name" --source "$dir" --max-days 90 < /dev/null \
    && echo "$name $hash" >> sent.txt \
    || echo "WARNING: history of $name not sent"
  rm -rf "$dir"
done < changed.tsv
```

The plan must show the commands that write both lists, and drop malformed hashes, because one bad `--commit` rejects the
whole build. Compare with the pieces already sent (`sent.txt`), so that a failed one is tried again. Looking that list
up must not be able to stop `record build`.

Sending history is the slow part with many repositories, especially from a self-hosted Git server:

- Until `subset` is on, run it in one scheduled job, or in a parallel branch beside the tests. A step between
  `record session` and the tests delays them. Once `subset` is on, changed pieces must be sent before it.
- If several runs test the same versions, send the history from one of them.
- Show the clone credential in the snippet itself, and say to remove it if every repository is public. Without one,
  every private repository silently counts as unchanged.
- Don't put this loop under another `timeout` command: the limits above already end it, and a nested one can leave a
  clone running.
- Reuse a mirror on a persistent disk or a cache if there is one. Agents created for each run, such as Kubernetes pods,
  start empty. Don't use `--filter=blob:none`, because the changes can't be read.

For a bulk deploy, the CD job records every service, then fails its own step if any is missing:

```sh
# In a step that may fail without failing the job, with one time limit for the whole step.
# expected.txt lists the services with recorded builds. running.txt has "SERVICE VERSION" lines from the live state
ok=0
while read -r service; do
  [ -n "$service" ] || continue
  version=$(awk -v s="$service" '$1 == s { print $2 }' running.txt)
  smart-tests record deployment --environment staging --service "$service" --build "$service-$version" \
    < /dev/null > deployment.log 2>&1 || true
  if grep -q "now points to build" deployment.log; then ok=$((ok + 1)); else echo "MISSING: $service $version"; fi
done < expected.txt
test "$ok" -eq "$(grep -c . expected.txt)"
```

If the CD job also records the builds, it does so just before, with `--build "$service-$version"` and one `--commit`.

## Step 4: Settle the build names

List every build name, who records it, and how each consumer gets **exactly the same string**.

- **Unique per build.** If a version can be rebuilt (release candidates, snapshots), add the CI build number.
  Jenkins multibranch jobs number each branch separately, so there the branch is needed in the name too.
  Recording the same name twice goes wrong either way: without components, the new commits overwrite the old ones,
  so older results point at the wrong source. With components or an environment, the server rejects the second
  recording and keeps the old versions.
- **Retries of a test job.** If the versions are fixed, keep the same build name and only record a new session.
  Don't make `record session` depend on the exit code of `record build`: with components, a repeated `record build` is
  rejected even if nothing changed, but the first build is still there and the session works.
  If the job tests a shared environment that may have changed, add the attempt number to the name.
- **No `/`.** The CLI rejects it. Names made from branches (`release/4.2-118`) need the same replacement on both
  sides. Avoid `/` in `--service` and `--environment` too: the CLI doesn't check them, and the deployment isn't
  recorded.
- **Handed over explicitly.** Pass the name as a job parameter, or publish it in a small file next to the
  artifact so that CD can read it. If the version is already unique, both sides can derive the name from it.
  If the artifact itself is overwritten under the same version, a test may install a different build from the one
  recorded. Handing over the build name doesn't fix that. The artifact needs a unique name too, used by every
  install step in tests and CD. Keep publishing the old name as well until everything uses the new one. List it under "Changes needed first".
- **"latest" resolved once.** Look up the real version once, then use that same variable in the install command and in
  the build name or `--component`.
- **Component, service, and `--source` names stay the same** from build to build. Use the same name for one piece
  everywhere.

## Step 5: Check the plan against how the CLI behaves

These are facts about the product. Use them to answer questions instead of passing the questions on.

| Topic | Behavior |
|---|---|
| Failure is quiet | When the server rejects a build, for example because a `--component` doesn't exist, `record build` prints an error and **exits 0**. `\|\| echo WARNING` and `&&` don't catch it. With `SMART_TESTS_REPORT_ERROR=1`, `record build`, `record commit`, `record session`, and `record tests` exit non-zero, so set it in every job that calls the CLI. It also stops `record build` when commit collection fails, so the build isn't recorded until that is fixed. Guard each command, so that a Smart Tests problem shows a warning but never fails a build, a deployment, or a test run. Guard everything you add, not only the CLI command: the credential lookup, checkout, agent, and installation too. On every CI system, give each added step one time limit that covers installation and loops and is well below the limit of the job. In Jenkins, use the wrapper under "Jenkins" below. |
| `record deployment` failure | If the build was never recorded, it also exits 0, and the variable above has no effect. Success prints `now points to build`, so check for that text in a separate step that may fail (such as `allow_failure: true`). The environment keeps pointing at the previous build, so later tests are attributed to the wrong version. Say so in the report, and have someone watch for the failed step. |
| `--include-environment` with nothing deployed | The build is recorded **without** components, and the command exits 0. Run `record deployment` once for everything already deployed before turning this on. Adding a hook to a CD tool doesn't run it. |
| Order | A component's build must be recorded before anything refers to it. Don't enforce this by making a release or deploy job depend on a Smart Tests job, which could block a release. Use a guarded step in an existing job. Versions already in use were built before Smart Tests, so either record them from their original commits with `--timestamp` and a `--max-days` that reaches back from today past those commits, or start with the next version. In that case, move every version file that pins an old version to a recorded one before turning on the job that uses it. Record old versions first, oldest to newest: commits older than ones already collected may not be sent later. |
| Nested components | They work. If `platform` includes `crypto`, a build that includes `platform` gets the commits of both. |
| Snapshot | Components and environments are resolved when `record build` runs. Later deployments don't change that build, so a deployment during a test run isn't reflected. |
| Same workspace | All pipelines, CI and CD, must use a token for the same Smart Tests workspace. Otherwise names don't resolve. |
| Combining options | `--source`, `--component`, and `--include-environment` work together. `--commit` makes the command ignore `--source`, so don't use both. If you give neither, the CLI records the current directory under the name `.`, so always pass `--source NAME=DIR`. |
| Commit history | A build stores only a hash per repository. The changes come from `record build --source` or `record commit` on a full clone. If the server doesn't have the commit, that repository **silently counts as unchanged**. So for pieces recorded with `--commit`, send the history of each one whose version changed, as in Step 3. A nightly job is fine for the first load, but it misses versions that a pull request has just introduced. |
| Commit hashes | Use the full 40 characters. Short hashes are accepted but never match a commit. |
| Many repositories | Record each repository once, not once per artifact, and name it after the repository. Several entries in a manifest can share one, so remove duplicates in the snippet, and warn if their commits differ. The more repositories a build has, the fewer recent commits of each are considered. If a build has more than about 20, list it as a question for CloudBees before `subset` is turned on. Record all of them from the start anyway. |
| Branch | Always pass `--branch`. CI checkouts are often detached, which makes the command fail, and Jenkins may record `origin/main` instead of `main` (use `${GIT_BRANCH#origin/}`; `BRANCH_NAME` exists only in multibranch jobs). For a combined build, use the branch of the product under test, not of the test repository. If there is no single branch, as on a shared environment, use a fixed name for that line of development, such as `3.x`. If one job tests several release lines, derive the name from the version. Don't use one name for all of them, or the exact release version. |
| Shallow clones | `record build` collects commits from the clone, 30 days back by default (`--max-days`), and `--depth 1` hides them. Use a full clone. If repositories are pinned to tags or old commits, set `--max-days` to reach back past the oldest version in use; otherwise only the pinned commit itself is sent. Or keep the shallow clone with `--source ... --no-commit-collection`, and run `smart-tests record commit --name NAME --source DIR` in jobs that have full clones. `--no-commit-collection` applies to every `--source` in the command, so each of those repositories needs `record commit`. Prefer the full clone if its cost is acceptable, because the change stays in one job. |
| `record commit` naming | It takes `--name NAME --source DIR`. `--source NAME=DIR` works only on `record build`. |
| Submodules | Included automatically if they are checked out. Don't list them. |
| `record deployment --build` | Takes a build name, not an alias. |
| Removed or rolled-back services | A rollback must run `record deployment` again with the old build. There is no command to remove a retired service from an environment, so raise this with CloudBees if services are retired. |
| Runtime | Python 3.13 or later (`uv tool install smart-tests-cli` provides it), and Java where commits are collected: without it, `record build` exits 1 and records nothing, unless `--no-commit-collection` is used. This includes the test job that records the combined build. List every agent label and image that needs the CLI, Java, or a full clone under "Changes needed first". Follow each image to its Dockerfile if you have it, and look for overrides and pinned tags. A CD job that only runs `record deployment` doesn't need Java or a Git clone. If the deploy image is minimal, use a separate job with its own image. |
| Token | `SMART_TESTS_TOKEN`, from each system's secret store. |

`record deployment --file` depends on builds sent by another integration, so don't use it in this plan.

For the test side, keep the plan short:

- `record session` once per combined build, test suite, and environment. Pass its ID to every shard of that suite;
  shards on other machines don't have `session.txt`. Keep `--test-suite` the same across environments, and pass each
  difference (runtime version, OS, network) as its own `--flavor KEY=VALUE`.
- Check the parameters of each test workflow for runs that change what is tested, such as fault injection or debug
  modes. Don't record those, or give them their own suite.
- If one shard runs the same tests in several configurations or modes, such as TLS on and off or two database
  types, create one session for each with its own `--flavor`, and record each report directory separately. Hand over and use each session on its own,
  so that one that failed doesn't lose the results of the others. Look for this in test manifests too. If you
  can't tell the reports apart, make answering that a rollout step before anything is recorded.
- Find the runner by following the test job to the script that starts the tests, and look for `gradlew`, `mvn`,
  `pytest`, or `npm`. Ask only about what is still unknown, such as the report path.
- `record tests <runner>` in every shard, in a step that runs even when tests fail. Clear old reports first if
  workspaces are reused. **Pass the report files (`results/*.xml`), not a directory.** Several runners (`file`,
  `jest`, `playwright`, `cypress`) record nothing from a directory and still exit 0, although `--help` says
  "directories". After the first run, check in every shard that the output reports a "Tests found" number above zero,
  and list the shards that run no tests.
  Quote patterns with `**` so that the CLI expands them. Unquoted, `sh` matches only one directory level.
  **Use one `record tests` command per pattern.** If one pattern matches nothing, the CLI can drop the
  results of all of them and still exit 0, even with `SMART_TESTS_REPORT_ERROR=1`. This is common with Surefire plus
  Failsafe reports.
- If one session holds the tests of many modules, in turn or in parallel shards, add `--group MODULE` to `record tests`
  from the start. It can't be added to old results.
- For Playwright with retries, use `--json` and the JSON report. JUnit loses the failed first attempts.
- If the test tool has no runner of its own, use `record tests file`. Each test case in the XML needs a `file`
  attribute, or name another one with `--file-path-attribute`.
- For pytest, add `-o junit_family=legacy` to the pytest command. Otherwise results have no file names and don't
  match `subset`.
- `subset` goes after `record session` and before the tests. It is the last rollout step: keep
  `--observation` on `record session` (`subset` rejects it), so that every test still runs, and remove it later to
  start skipping tests. Its input must use exactly the same test names or paths as the recorded results, so compare
  them first. If the tests are already split into shards, how the two combine is an open question for the user.

### Jenkins

Wrap every added block like this. `catchError` must be the **outermost** step:

```groovy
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
          rm -f session.txt
          limit=; timeout 5 true 2>/dev/null && limit="timeout 600"
          [ -n "$limit" ] || echo "WARNING: no usable timeout command, running without a time limit"
          $limit sh smart-tests-build.sh
        '''
      } finally {
        // Also after a failure or time limit. With several sessions, hand over each one this way
        env.SMART_TESTS_SESSION = fileExists('session.txt') ? readFile('session.txt').trim() : ''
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
        unstash 'smart-tests-history'   // changed.tsv and the history loop from Step 3, which limits its own time
        sh 'sh smart-tests-history.sh'
      }
    }
  }
}
```

- **Inside `catchError`:** `withCredentials`, `sshagent`, `container`, and any `node` you add. A wrong credential ID then
  marks the stage UNSTABLE. Outside, it fails the build.
- **Time limit.** Don't rely on the Jenkins `timeout` step alone: when it expires, the build is marked `ABORTED`, even
  inside `catchError`. The shell command `timeout 600 ...` is for `sh` steps on Linux. macOS doesn't have it by default,
  old BusyBox versions use another syntax and would run nothing, and on Windows `timeout` is a different command. So
  test it first, as above. For `bat`, `powershell`, and macOS, put this inside `catchError` instead:
  `try { timeout(time: 10, unit: 'MINUTES') { ... } } catch (org.jenkinsci.plugins.workflow.steps.FlowInterruptedException e) { error('Smart Tests timed out') }`.
  Keep that limit short, because a manual abort during it stops only this block.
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

`review-ci-integration` covers the details for each CI system.

If you need an option that isn't covered here, check `smart-tests <command> --help`. Don't guess.

## Step 6: Write the report

Write `smart-tests-integration-plan.md` in the directory that holds the pipelines, with these sections in this
order. Keep the text outside code blocks, including tables, under 1,200 words (count them), state each fact in one
section only, and show one snippet per kind of pipeline, not one per module. For one repository built and tested in one
job, keep it under about 400 words and write "Not applicable" for sections that don't apply.

1. **Summary.** Five lines or fewer: how the software is put together and how builds will be recorded.
2. **Pipeline map.** A text diagram from repositories to tests, including CD.
3. **Commands.** A table: pipeline, CI/CD system, position (after which step), command, and evidence. Evidence is
   the file and stage you read, "user said", or "assumed".
4. **Snippets.** The exact commands from the table, with real variable names from the pipelines, in the
   language of the file they go into. Follow the snippet rules below.
5. **Build names.** A table: name pattern, recorded by, used by, and how it is handed over.
6. **Changes needed first.** Such as shallow clones, reused versions, or test results lost when tests fail.
7. **Rollout order.** Old versions still in use first, then regular recording in the producers, then the test jobs
   that refer to them. CD comes before any job that uses `--include-environment`. If the answer to an open question
   could break an existing job or make the recorded data wrong, make answering it a step before that change. If files
   disagree about which pipeline builds or deploys something, say which one the plan follows, and make confirming it the
   first step. Changes that depend on each other go live in the same step.
8. **Open questions.** What you couldn't see or confirm, who can answer, and what the answer would change. Don't list
   anything Step 5 answers.

**Snippet rules.** The snippets will be pasted into pipelines that already work, so re-read each one in place in the
original file:

- Show the code that keeps recording running when tests fail (`try`/`finally`, `post { always }`, `if: always()`),
  not a comment about it.
- Match the syntax at that position. Inside a Jenkins `script` block or a scripted pipeline, use
  `stage('X') { ... }` without `steps`. In declarative `steps`, put `def`, assignments, and `try` inside
  `script { }`. Avoid backslash escapes such as `\.` in Groovy strings.
- Don't add a command after an existing `a && b` line in a shell script. `set -e` doesn't stop when `a` fails there,
  so a failed build or install would be recorded as successful. Put `a` and `b` on separate lines first.
- If the file already has a block that may appear only once (such as `environment`, `parameters`, or `post`), show
  the lines to add inside it, not a second block.
- If a deploy script accepts any package, work out the service from what was deployed, and skip unknown ones.
- Prefer a guarded step in a job the tests already depend on. A new job in front of them is one more thing that can stop
  them.
- Before saying that a snippet fits other modules too, compare the edited job in each file you have, and list the files
  where the edit differs. For lists such as `needs`, say what to add, and never give a replacement list.
- When adding to JSON or another quoted string, show the neighboring lines, with their escaping and commas.
- Define every new variable and parameter. If an existing job gets a new parameter, fall back to today's value when
  it is empty.
- Use placeholders only for values, and write them as `YOUR_GIT_CREDENTIAL_ID`. **Never put `<...>` in a shell or Groovy
  snippet:** a shell reads `<X>` as a file redirect. If the test runner is unknown, say that the snippet can't go live
  until it is filled in. Before finishing, search the snippets for `<` followed by a letter.

**Check for gaps.** If a file or directory lists the installed versions, compare it with the report. Every entry must be
recorded or left out with a reason. Similar entries can share one row. Before writing that a file is missing, list its
directory.

**Make it safe to share.** Use placeholders for hostnames, URLs, credentials, and people. Keep repository, package,
and variable names, because the snippets need them. Search the finished file for each hostname and secret you saw.
If you found a hardcoded credential, tell the user directly, and leave it out of the report.

Finish by telling the user:

- where the report is, and the most important open questions
- that the report contains their repository and product names, and that they should read it before sharing. Offer to
  replace the names if they are confidential.
- that `review-ci-integration` can check the commands once they are added

## Request

$ARGUMENTS
