# 05 CI standard (ci-v1)

One CI standard for every repo. A project opts in with `ci-standard: v1` once its FAIL rows are closed; until then the checker only advises.

## What depends on your runners

Most rules hold anywhere: explicit permissions, timeouts, pinned actions, one concurrency group, no untrusted input in `run:`, docs-only changes skip heavy jobs, a clear verdict per commit. A few exist because the author has **a few self-hosted runners** shared by several projects:

| Only for few shared runners | With enough hosted runners |
|---|---|
| [Runners](#runners): self-hosted first, size classes, watchdog | use hosted runners, drop this section |
| [Sequential](#sequential) and rule W3: no parallel jobs | a matrix is fine; keep `timeout-minutes` |
| collapsing pushes into one pending batch run | a run per push is fine; automatic revert then covers more |

W10 applies only where jobs run on Windows runners.

## Runners

- Self-hosted first; hosted only as a fallback for light jobs and only inside the free quota. A watchdog reruns a light workflow on hosted after it queued too long and hosted spend is under 80 %; heavy jobs never move to hosted; at 95 % spend or blocked jobs, the owner switches the repo variable to self-only.
- Two size classes by label: a quick class (quick housekeeping: alerts, merge, hygiene, digests) and a heavy class (tests, sweeps, builds). Labels are declared in the actionlint config. Small jobs can live on cheap always-on Linux boxes; anything that needs the local model or a Windows shell is big.
- Never run fork-event jobs on self-hosted runners. Never give public repos access to a self-hosted group.
- Windows runners: `powershell` or `cmd`, never a literal `shell: bash`. Managed workflows install what they need into the runner tool cache and assume nothing on PATH.

## Sequential

Jobs run one after another: one job with steps, or a `needs:` chain. `strategy.matrix` only with `max-parallel: 1`. Parallelism belongs inside a job (`pytest -n auto`). Reason: runners are few and parallel jobs only starve other projects.

## What runs when

| Event | Runs |
|---|---|
| push to `main` | project CI (`ci.yml`, name `CI`), filtered by paths |
| pull_request | the same, in its fast form |
| schedule / dispatch | heavy jobs only (sweeps, benchmarks, renders, audits) |
| workflow_run | meta workflows only, filtered by branches or a job-level `if` |

No push + PR duplicates: push triggers on `main` only. Backlog bookkeeping commits carry `[skip ci]`, each under [its contract](04-task-factory.md#commits-that-skip-ci).

**Check cache (observe only so far).** When `main` moved but the change did not, only an allowlist of files that cannot affect the result (synced skill copies and paths the project names) may let the check skip the heavy project command. CI files, hooks, settings, scripts and manifests are never on it, and anything unknown means a full run. By default (`check-cache: observe`) the check still runs in full and only records what it would have skipped.

## Batch model

A PR runs only fast checks: gate, lint, types, fast tests, tests of touched paths. The full CI runs once per batch on `main`: `cancel-in-progress` is false on `main` so a running batch finishes, and newer pushes collapse into one pending run on the latest sha, so the parent of a pushed commit may never have been tested. A red batch blocks pushes (`red-main`) until a commit with `Fixes-red:` fixes or reverts the culprit.

Touched-path tests: on a PR, run only tests whose import graph reaches changed files; on `main`, everything. Any doubt (docs, config, workflows, conftest, empty diff, unknown stack, shared-path prefix) means full. The gate stays full, so a missed test is caught there.

## Docs-only changes must not run heavy CI

Order of preference: (1) `paths`/`paths-ignore` filters; (2) a scope step that decides from the diff against the **head of the last green run of that workflow on `main`** (never the parent of the pushed range) and skips code jobs by `needs`/`if`, when tests read docs; when that commit is unknown or cannot be read, everything runs. A short job that reads only the pushed range (secret scan, main guard) takes one concurrency group per commit instead, so none is replaced; (3) the CI-verdict tool reports a filtered sha as [not applicable](04-task-factory.md#ci-verdict) when the filters prove it (recommendation); otherwise it stays pending.

## Mechanical rules (checker, text-based, no YAML library needed)

| Id | Rule |
|---|---|
| W1 | `permissions:` at top level or on every job; default `contents: read` |
| W2 | every job has `timeout-minutes`; over 60 only without push/PR triggers |
| W3 | matrix only with `max-parallel: 1` |
| W4 | push/PR workflows have `concurrency` |
| W5 | `push:` only on `branches: [main]` |
| W6 | `workflow_run` filtered by branches |
| W7 | push/PR workflows have a paths filter or a docs-only scope step |
| W8 | third-party actions pinned by commit SHA |
| W9 | warning: network install or download without a retry or timeout setting |
| W10 | no literal `shell: bash` in a workflow that runs on the Windows runners |
| W11 | untrusted expressions (`inputs.*`, `github.event.*`, `head_ref`, `ref_name`) never inside `run:`; pass them through `env:` |
| W12 | first-party actions pinned by commit SHA too |
| W13 | a workflow that runs an AI action gates on the author's association (owner, member, collaborator) |
| W14 | warning: push+PR workflow cancels a running `main` run (batch model wants it to finish) |
| W15 | warning: `continue-on-error` without a reason comment |
| W16 | warning: a scanner step that cannot fail |

Exceptions: `ci-allow: <rule> <file> until YYYY-MM-DD <reason>`; an expired exception fails.

## Two levels of checks

Every automatic check has one of two levels, so a text change cannot stop the pipeline:

- **Bug (blocks):** a skill no longer loads, a secret or private data in a file, a missing licence, a parsed file that is broken, a workflow rule marked FAIL.
- **Warning (merges):** everything else. Warnings are listed, fixed in batches, and become bugs only past a second limit (a count or an age).

A new rule starts as a warning, is run in advisory mode against **all** projects first (a contract test), and fails only after that. Checks are never switched off to get green. A synced file that changes a gate reaches projects through the sync, so the central repo is the only place a rule is edited.

## Naming

Workflow files kebab-case; standard managed ones carry a prefix, project-owned ones do not; per-push CI of every repo is `ci.yml` named `CI`. Workflow `name:` is short human text without commas. Every job has a kebab-case id and a `name:` that says the action with the runner in brackets. Every `workflow_run.workflows` entry equals an existing workflow's `name`. A test checks all of it.

## Audit and economy

A weekly audit lists waste (see factory doc) and keeps one issue open while there are findings; an agent looks only while it is open. Hygiene tools are pinned by version and checksum and cached.

## No version-bump bots, no model review

Dependency bump PRs and model-based PR review were removed on purpose (cost, noise, reviewer fatigue). Alerts stay on as notifications. Bumps are done by hand or by a backlog row. Pins by commit SHA do not update themselves, so review them by hand on a schedule (for example monthly) and when a security advisory names an action you use.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
