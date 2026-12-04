[![StepSecurity Maintained Action](https://raw.githubusercontent.com/step-security/maintained-actions-assets/main/assets/maintained-action-banner.png)](https://docs.stepsecurity.io/actions/stepsecurity-maintained-actions)

# Action Nx Command

This is git action that executes NX commands

## Inspiration

Started with the great work from
[https://github.com/MansaGroup/nrwl-nx-action](https://github.com/MansaGroup/nrwl-nx-action)
and updated to support base/head commits, removed deprecated support for
NX_RUN_GROUP, and added support for additional arguments

## Usage

By default, the action will try to run the provided tasks only on the affected
projects. This behavior can be modified using the different inputs (see below).

> workflow.yml

```yaml
---
- name: Checkout
  uses: actions/checkout@v7
  with:
    fetch-depth: 0

- uses: step-security/action-nx-command@v2
  with:
    targets: lint,build,deploy
```

This step will run three targets: `lint`, `build` and `deploy`, sequentially
only on the affected projects

> Note: By default, the checkout action will only clone the latest commit of the
> branch, which will cause issues as Nx needs to compute the difference between
> the `base` and `head`. Using the `fetch-depth: 0` parameter will clone the
> entire repository, which is not optimal but functional.

## Inputs

This GitHub action can take several inputs to configure its behaviors:

| Name                  | Type                 | Default | Example            | Description                                                                        |
| --------------------- | -------------------- | ------- | ------------------ | ---------------------------------------------------------------------------------- |
| affected              | Boolean              | `true`  | `true`             | Run the targets on the affected projects since the last modifications (more below) |
| all                   | Boolean              | `false` | `true`             | Run the targets on all the projects of the Nx workspace                            |
| args                  | String               |         | `--key="value"`    | Optional args to append to the Nx commands                                         |
| baseBoundaryOverride  | String               |         |                    | Parameter to use for overriding nx base commit                                     |
| headBoundaryOverride  | String               |         |                    | Parameter to use for overriding nx head commit                                     |
| projects              | Comma-separated list |         | `frontend,backend` | List of projects to use (more below)                                               |
| setNxBranchToPrNumber | Boolean              | `false` | `true`             | Set the NX_BRANCH environment variable to the pull request number                  |
| targets               | Comma-separated list |         | `lint,test,build`  | List of targets to execute                                                         |
| workingDirectory      | String               |         | `myNxFolder`       | Path to the Nx workspace, needed if not the repository root                        |

### `all` and `affected`

`all` and `affected` are mutually exclusive.

### `projects`

When defined, will skip the `all` and `affected` inputs.

### `affected`

When set to `true`, the affected detection will depend on the event type of the
workflow:

- Inside a **pull request** context, the action will use the base and head Git
  references
- Otherwise, will compute the difference between the `HEAD` and the last commit;
  unless base/head overrides provided

## Examples

### Run one target on all the affected projects (default)

This will run the `build` target on all the affected projects. **This is the
default behavior.**

```yaml
---
- uses: step-security/action-nx-command@v2
  with:
    targets: build
    affected: 'true' # Defaults to true, therefore optional
```

### Run multiple targets to all projects

This will run three targets: `lint`, `test` and `build` to all the projects of
the workspace.

```yaml
---
- uses: step-security/action-nx-command@v2
  with:
    targets: lint,test,build
    all: 'true'
```

### Run one target on some projects

This will run the `build` target on the `frontend` and `backend` projects only.

```yaml
---
- uses: step-security/action-nx-command@v2
  with:
    targets: build
    projects: frontend,backend
```

### Send extra arguments to the nx command

This will skip the nx cloud (assuming nx cloud enabled in nx.json) and enable
extra logging and run 3 tasks in parallel

> workflow.yml

```yaml
---
- uses: step-security/action-nx-command@v2
  with:
    targets: build
    args: --skip-nx-cloud --verbose --parallel=3
```
