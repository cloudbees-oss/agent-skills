# CloudBees Smart Tests Agent Skills

See [top level README](../../README.md) for installation.

## Skills

- `expert`: Answer CloudBees Smart Tests product questions using the CLI and product documentation.
- `assess-adoption-fit`: Assess whether a target project directory is likely to benefit from Smart Tests by checking CI configuration, serial CI duration, reruns/flakiness, and CI frequency.
- `plan-pipeline-integration`: Plan where the Smart Tests CLI commands go in build, deploy (CD), and test pipelines, and with which options, before adding them. Focuses on recording builds for complex setups, such as many repositories assembled into one artifact or services deployed separately. Produces a report you can share.
- `review-ci-integration`: Review a CI pipeline's Smart Tests CLI integration (GitHub Actions, Jenkins, CircleCI, Screwdriver) before merging, to catch mistakes like missing always-run reporting, shallow clones, session IDs not passed between steps, and unsafe token handling.

## Usage

Ask your agent to use the relevant skill by name.

For Smart Tests product questions:

```text
Use $expert to explain how CloudBees Smart Tests works with GitHub Actions.
```

For adoption-fit checks:

```text
Use $assess-adoption-fit to assess whether ./services/api is likely to benefit from CloudBees Smart Tests.
```

The adoption-fit check first inspects local CI configuration in the target directory and repository. When credentials are already available, it can also inspect recent CI history from GitHub Actions, AWS CodeBuild, or Jenkins. The result is one of:

- `Effective`: there is enough evidence that Smart Tests is likely worth evaluating.
- `Low`: Smart Tests may still work, but the available evidence suggests limited practical value.
- `Unknown`: the agent could not collect enough evidence to decide.

For planning a new integration across CI and CD pipelines:

```text
Use $plan-pipeline-integration to work out where the Smart Tests commands belong in the pipelines under ./build, ./deploy, and ./e2e-tests.
```

Run it where the agent can read the pipeline files, such as a directory that holds clones of the relevant repositories. It doesn't need the product source code, a Smart Tests account, or the CLI. It writes `smart-tests-integration-plan.md`; read it before sharing.

The skill tells the agent to only read your files and to run nothing from them, but instructions can't guarantee that. Run it on disposable copies of your pipeline repositories, preferably with an agent that can write only to that directory and has no access to credentials.

For reviewing a CI integration before merging:

```text
Use $review-ci-integration to review the Smart Tests setup in .github/workflows/ci.yml before I merge it.
```
