# 04 Task factory

A factory is a pipeline where agents take tasks from a queue and deliver verified changes to `main` without a person approving each step. The person is on the loop, not in it. It is "dark" for code (deterministic gates instead of human review) with three human touchpoints: goals, owner decisions, the morning review.

Not a factory: media production, publishing and anything the owner must confirm per item. A project marks that with `lane: content`; the dispatcher never takes such rows.

## Backlog

A table in the repo, one format everywhere: [BF-v1](backlog-format.md). Row order is queue order; an optional `Priority` column overrides it. `docs/tasks/<ID>.md` holds details. Done rows move to an archive file; an ID lives in exactly one file. Fragments (`changelog.d/`) keep changelog edits out of the contended backlog file; a `close` and `tidy` step folds them in with the sha.

### Task classes (Tag column)

| Tag | Meaning | Model |
|---|---|---|
| `auto` | code, tests, CI, docs; cloud session | cheap default |
| `mech` | mechanical work (formatting, ledger rows, doc checks); failure is redone on the default and logged as escalated | smallest |
| `auto+local[+gpu]` | needs the owner's machine or GPU | default |
| `design` | decision work where the project opted in; recorded as Proposed | strong, then hand the plan to the default |
| `studio` | a batched long job (see skills catalog) | default |
| `needs-owner` | only the owner decides or does it | none |

## Operations

All are subcommands of one stdlib script, `factory`. Verdict lines are fixed so agents and dashboards parse them.

| Command | Output / meaning |
|---|---|
| `deps <ID>` | `DEPS: OK` / `NOT READY ... waiting on ...` / unknown. Dependencies: IDs, ranges, `repo#ID` across repos (sibling checkout, else API; unreachable counts as not done), decision IDs |
| `next [--executor ...]` | first `todo` task of an allowed class whose deps are done, with `model=<m>`; `NEXT: none` |
| `claim <ID> --by <thread>` | pushes a status-only commit marked `[skip ci]` to `main` before work: `CLAIM: OK`; second taker gets `TAKEN`; second claim in a session gets `REFUSED one task per session` |
| `sync` | fetch + rebase; a conflict confined to backlog rows keeps the local row and re-applies the claims on main; any other conflict aborts |
| `release <ID>` / `--stale` | back to `todo` (dead thread); stale = older than `claim-ttl` (6 h) |
| `pause <ID> --remaining "..."` | usage limit hit: push the green slice, record what is left |
| `ci [sha] [--wait]` | verdict over **every** push workflow of the commit: success (0), failure plus failing lines (1), pending / cancelled / none / blocked (2). `blocked` = jobs never got a runner (quota), not your code. `--wait` blocks silently for the p90 recorded duration x1.25+1, capped by `ci-max-wait` (default 9 min); a superseded cancelled run on a collapsed main sha reports the batch run |
| `lint [--changed]` | acceptance lint for open `auto` rows |
| `format` | BF-v1 check |
| `status [--json]` | counts per status, owner queue, READY rows per executor, dispatch decision; JSON feeds a dashboard |
| `close <sha>` | marks a claimed row done when its task commit is an ancestor of `sha` and CI of `sha` is green; note records both shas. A red task commit does not strand the row once main is green again |
| `dispatch` | the unattended gate, below |
| `automerge`, `alert`, `branches`, `owner-digest`, `audit`, `minutes`, `watchdog` | CI-side jobs, below |

### Claim lock

The `in-progress` status is the first commit on `main`. Because the push is the lock, two dispatchers cannot start the same task and no database is needed. `wip: N` caps claimed rows at once (default 1: trunk), `cap: N` caps claims per UTC day (default 4).

## Worker protocol

Run in this order, exactly once per session: claim; sync; read row and named docs; tests first; smallest change; gate; commit; rebase; push; one CI verdict; report; end. The detail is in [02 Daily workflow](02-workflow.md). Mid-task design questions: implement the documented default as data marked Proposed if there is one, else stop, add a `design` or `needs-owner` row and set the task `blocked (<reason>)`.

## Dispatcher

A scheduled routine (one per project, a stub prompt pasted once; logic lives in the repo) starts a fresh session. The session runs `release --stale`, then `dispatch`:

- `DISPATCH: SKIP (<reason>)`: print it and stop. Skip reasons in order: kill switch off (default), quiet hours, content lane, usage-limit pause cooling down (default 5 h), wip reached, daily cap reached, nothing ready (needs-owner, design and local rows are never taken).
- `DISPATCH: GO <ID> <title> model=<m> rules: ...`: claim, do the task, push, end the session. The next run takes the next row in a fresh session.

Templates: [templates/dispatcher-stub.md](../templates/dispatcher-stub.md). A single-machine cross-repo variant decides for all repos in one pass and adds a usage-limit check and a local-model route; it prints `START <ID>`, `PAUSED (limit)`, `LOCAL <ID>`, `SKIP (reason)` and is dry-run by default.

Failure modes: usage limit (row paused, cooldown), overlapping runs (loser gets TAKEN), dead session holding a claim (stale release after TTL), red CI after push (same session fixes or reverts; red main opens an alert), routine cannot clone the repo (session fails to start; check in a pilot).

## CI-side automation (all deterministic, no model)

| Job | Trigger | Does |
|---|---|---|
| automerge | label `automerge`, workflow_run | squash-merges a PR when every workflow on its head is green; deletes the head branch; does not rebase when only behind main |
| alert | CI on main finishes red | one issue per incident, closed when green; scheduled workflows get their own alert issue |
| close | CI green | `close <sha>` |
| branches | schedule | sweeps merged and closed PR branches |
| main guard | push | force pushes and merge commits open an issue |
| audit (weekly) | schedule | lists waste: timeouts, duplicate runs of one sha, branch pushes, cancelled share over 25 %, hosted minutes, heavy CI on docs commits, queue p90 |
| owner digest (weekly) | schedule | one standing issue with every `needs-owner` row and issue across repos, the KPI table, PRs with neither `automerge` nor `needs-owner`, and a risk audit |
| intake | issue label | turns issues into backlog rows (one issue per task) |
| token watch, CI history | schedule | store daily numbers for the dashboard |

The risk audit takes three random merged `risk` PRs of the week (seeded by ISO week, skipping those audited), applies rule-based blind findings (`blocker`, `warn`, `info`) as digest lines; a blocker (red CI on the merge commit, or a later revert) opens a `needs-owner` issue. It reports only.

## Intake

Owner message in chat becomes a backlog row (draft one issue or row per task, never batch a whole wave into one thread). Later, an issue label feeds the same table through the intake workflow. Splitting rule: one task per theme; threads claim rows so they do not overlap.

## Morning review (one message)

Done tasks with sha and CI, reverts and blocked rows with reasons, `status` owner queue, red or pending CI on `main`, the day's tokens and cost, hosted CI minutes, at most one proposed process change with its measured reason.

## Releases

Annotated SemVer tags by the owner only; the factory prepares notes and an owner row. A broken release is fixed by the next PATCH, never by moving a tag.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
