---
name: ci-workflows
description: "Change a CI workflow safely in a repository that agents work in: order of work, permissions and tokens, pinned actions, trial before the default branch, proof that a gate fails, back-out. Use when adding or editing a workflow, runner label or workflow check. Not for designing a delivery pipeline from scratch or for a red run."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/trunkline-harness"
---

# Changing a CI workflow

A rule a script can check belongs in the project's workflow checker with a test, not in prose. This is the order of work.

## Order
1. Read the nearest existing workflow and the project's CI rules. Do not add a workflow for what a step in an existing job can do.
2. Choose runner, then trigger. Push checks on the default branch only, pull requests on `pull_request`, heavy jobs on a schedule or manual dispatch.
3. Write it with `permissions: contents: read`, `timeout-minutes` on every job, `concurrency` that cancels stale runs for pull requests only, every action, first-party too, pinned by commit SHA, and no untrusted input (`github.event.*`, `inputs.*`) inside `run:`; pass it through `env:`.
4. Run the gate and the workflow checker. Fix findings; do not add exceptions to pass.
5. Trial it before it can hurt the default branch: a workflow already on the default branch with a manual dispatch trigger can be dispatched against a scratch branch; read the log tail. A new workflow file cannot be dispatched until it is on the default branch, and `schedule` and `workflow_run` triggers read the default branch: try the steps through a temporary pull request trigger, or say they were not tried and watch the first real run once.
6. Write the back-out step. If the workflow is copied into other repositories, check each copy on a scratch clone first.

## Tokens and runners
- The job token is limited by `permissions:`. A push or merge made with it starts no new workflow runs.
- A personal token is used only where the job token cannot act, only on that step, never on a step that runs project code or a fork's code.
- A new right or secret is an owner step. Do not widen permissions to make something pass.
- Code from forks never runs on a self-hosted runner. Self-hosted jobs start from a clean workspace and clean up in an always-run step.

## References
Read `references/pipeline-rules.md` before writing or reviewing a workflow or a runner setup script. For pipeline design, see `ci-pipeline-design` in [scriptless-devops-skills](https://github.com/theuntale/scriptless-devops-skills/tree/main/plugins/delivery/skills/ci-pipeline-design).

## Done when
The checker passes, the trial run (or the stated reason none is possible) is in the change description, and a new gate was seen to fail on a known-bad input.

## Stop when
The change needs a new secret, permission or paid runner: write the owner step and stop.
