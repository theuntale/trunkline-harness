# 01 Overview

## Principles

1. **Mechanisms over memory.** A rule that matters should be enforced by a script, a hook, a test or CI, because a rule that only lives in a prompt gets forgotten. Prose rules are for what no tool can check or has not been built to check, and the rules registry marks them as such. Some serious ones are still prose ([14](14-delegation.md#the-table)).
2. **Deterministic first, model second.** Checks, linting, searching, formatting and bookkeeping are scripts. The model reads their short result (`OK`, or the error lines and the tail).
3. **One task, one thread.** Context is the main cost and the main source of drift. A new task is a new session with a short brief.
4. **Trunk-based.** Agents push small commits to `main` after a green gate. Branches and PRs exist for risky changes after the first release. Where a project switches it on, a squash-merged PR that turned `main` red is re-run once and then reverted automatically; direct pushes are not reverted automatically and stay with their author. This is optional and its effect is not yet measured ([02](02-workflow.md), [04](04-task-factory.md)).
5. **Never wait.** An agent never sleeps, polls or watches CI or PRs. It pushes, makes one blocking verdict call per pushed sha (two per task at most), writes a report and ends. Automation catches red CI later.
6. **The human is on the loop.** The owner sets goals and order, answers `needs-owner` rows (canon, money, publishing, licences, anything irreversible), and reads a digest.
7. **Measure, then change.** Every process change cites a measured reason (tokens, rework, queue time), and a new guard is trialled in advisory mode on all projects before it can fail a build.

## Components

```
owner: goals, order, daily cap
        |
   backlog (table in the repo) <---- intake: issues / chat -> rows
        | next
   dispatcher (coordinator session or scheduled routine)
        | brief: task ID, row, docs to read, acceptance, model
   worker session (one task)
        | tests first -> gate -> push main
   CI (self-hosted or hosted)  --verdict-->  worker: fix once / revert / end
        |
   close (row done on green)  ->  digest (owner, daily/weekly)
        ^
   metrics: tokens, rework, usage, CI minutes, KPIs  ->  dashboard
```

| Component | Purpose | Doc |
|---|---|---|
| Gate | One command that prints `OK` or the failing tail; also a push hook | [03](03-gate-and-hooks.md) |
| Session hooks | Budget warnings and blocks, usage log, token summary, wait denial | [03](03-gate-and-hooks.md), [06](06-token-economy.md) |
| Task factory | Backlog, claim lock, dispatcher gate, CI verdict, close, digest | [04](04-task-factory.md) |
| CI standard | Mechanical workflow rules, runners, batch model | [05](05-ci-standard.md) |
| Token economy | Model routing, session budget, accounting, savings | [06](06-token-economy.md) |
| Skills | Central repository, sync into projects, usage tracking, reuse | [07](07-skills-system.md), [08](08-skills-catalog.md) |
| Metrics | KPIs, rework, owner digest, dashboard | [11](11-metrics.md) |

## Who decides what

| Owner | Agents |
|---|---|
| goals, backlog order, daily cap | pick the next ready `auto` task |
| `needs-owner` rows: canon, money, publishing, licences, hardware, irreversible actions | code, tests, CI, refactoring, docs that describe what was built |
| release rules, publishing outside the project, acting on a major release | release tags are cut automatically by CI (see [04](04-task-factory.md#releases)) |
| morning review | fix forward once, or revert all commits of that try |

## Repositories in the model

- **Project repos**: the products. Each carries a managed block in `CLAUDE.md`, a settings file with hooks, the harness scripts, synced skill copies, a backlog and a `skills.txt` configuration file.
- **Central skills repo**: the single source of truth for skills, the standard, the harness scripts and the sync tool. Projects never edit their copies; fixes happen centrally and flow out by sync.
- **Public repo (this one)**: documentation and process skills as text, exported by hand from the central repo's docs after a private-term scan.

## Configuration surface

One small text file per project, `.claude/skills.txt`, one entry per line, `#` comments. Typical keys (all optional):

| Key | Meaning |
|---|---|
| `standard: v1` | project follows the standard; sync installs the managed files |
| `check: <command>` | the project's own check, first one found on the machine is used |
| `backlog:` / `archive:` / `backlog-format: v1` | where the task table lives |
| `repair: observe\|on\|off` | offer a red or conflicting `automerge` pull request for one repair (default `observe`) |
| `wip: N`, `cap: N` | claimed tasks at once, claims per day |
| `queue-max: N` | the dispatcher takes no new task while more than N pull requests that are not drafts are open |
| `dispatch: on\|off` | unattended dispatcher kill switch (default off); stale release also changes rows only when it is `on` |
| `ci-max-wait: N` | minutes a single blocking CI verdict call may wait (0 = never) |
| `risk: <glob>` | extra risk paths |
| `model: sonnet` | default model written into settings |
| `budget: off` | remove the session budget hook |
| `red-main: block\|warn\|off` | refuse pushes while main is red |
| `test-guard: warn\|fail\|off` | test-weakening guard |
| `secret-scan`, `push-guard`, `risk-pin: warn\|…\|off` | how strict the [gate and pre-push checks](03-gate-and-hooks.md#gate) are |
| `destructive-guard: off\|warn\|on`, `destructive-allow:` | the [command guard](03-gate-and-hooks.md#guard-for-destructive-commands) |
| `backlog-writer: actions` | [one writer](04-task-factory.md#one-writer-for-the-backlog-quartermaster) for the backlog |
| `agents-check: v1`, `ci-standard: v1`, `private-terms: warn\|fail`, `quality: ...` | opt-ins to the mechanical checks |
| skill names, one per line | skills copied into the project |

Rule for every new key: default is off or advisory.

## Terms

| Term | Meaning here |
|---|---|
| harness | everything around the agent: checks, rules, task queue, cost tracking |
| main, trunk | the one shared branch; trunk-based means work lands there in small steps |
| CI, runner | automatic test runs on push; the machine that runs them |
| gate, stamp | the pre-push check; its record of exactly what passed |
| patch-id | git's hash of a change, the same after a clean rebase |
| claim | the commit that marks a backlog row as taken |
| canon | the settled facts of a product's world or design that only the owner changes |
| golden file | a saved expected output that a test compares against |
| p90 | the value that 90 % of measurements do not exceed |
| R0, R1, R2 | repository review depth: scripted scope check, review of what changed, full review |
| L0 to L3 | review levels of one change ([02](02-workflow.md#review-levels)) |

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
