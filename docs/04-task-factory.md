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
| `batch` | a batched long job (see skills catalog) | default |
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

Run in this order, exactly once per session: claim; sync; read row and named docs; tests first; smallest change; commit; rebase; gate; push; one CI verdict; report; end. The detail is in [02 Daily workflow](02-workflow.md). Mid-task design questions: implement the documented default as data marked Proposed if there is one, else stop, add a `design` or `needs-owner` row and set the task `blocked (<reason>)`.

## Dispatcher

A scheduled routine (one per project, a stub prompt pasted once; logic lives in the repo) starts a fresh session. The session runs `release --stale`, then `dispatch`:

- `DISPATCH: SKIP (<reason>)`: print it and stop. Skip reasons in order: kill switch off (default), quiet hours, content lane, usage-limit pause cooling down (default 5 h), wip reached, daily cap reached, nothing ready (needs-owner, design and local rows are never taken).
- `DISPATCH: GO <ID> <title> model=<m> rules: ...`: claim, do the task, push, end the session. The next run takes the next row in a fresh session.

Templates: [templates/dispatcher-stub.md](../templates/dispatcher-stub.md). A single-machine cross-repo variant decides for all repos in one pass and adds a usage-limit check and a local-model route; it prints `START <ID>`, `PAUSED (limit)`, `LOCAL <ID>`, `SKIP (reason)` and is dry-run by default.

Failure modes: usage limit (row paused, cooldown), overlapping runs (loser gets TAKEN), dead session holding a claim (stale release after TTL), red CI after push (same session fixes or reverts; red main opens an alert), routine cannot clone the repo (session fails to start; check in a pilot).

## CI-side automation (all deterministic, no model)

| Job | Trigger | Does |
|---|---|---|
| automerge | label `automerge`, workflow_run | squash-merges a PR when every workflow on its head is green and (with landing on, below) its head already contains `main`; deletes the head branch |
| alert | CI on main finishes red | one issue per incident, closed when green; scheduled workflows get their own alert issue |
| close | CI green | `close <sha>` |
| branches | schedule | sweeps merged and closed PR branches |
| main guard | push | force pushes and merge commits open an issue |
| audit (weekly) | schedule | lists waste: timeouts, duplicate runs of one sha, branch pushes, cancelled share over 25 %, hosted minutes, heavy CI on docs commits, queue p90 |
| owner digest (weekly) | schedule | one standing issue with every `needs-owner` row and issue across repos, the KPI table, PRs with neither `automerge` nor `needs-owner`, and a risk audit |
| intake | issue label | turns issues into backlog rows (one issue per task) |
| token watch, CI history | schedule | store daily numbers for the dashboard |

The risk audit takes three random merged `risk` PRs of the week (seeded by ISO week, skipping those audited), applies rule-based blind findings (`blocker`, `warn`, `info`) as digest lines; a blocker (red CI on the merge commit, or a later revert) opens a `needs-owner` issue. It reports only.

## Landing: `main` only moves to a tested state

Without branch protection (not available on every plan), many PRs that were green against an old `main` can merge and break it together. The landing rule closes this per project (`landing: observe|on|off`, `observe` first):

- A green PR is merged only when its head **already contains the current `main`**. A PR that is behind gets its branch updated and its CI runs again on that state.
- One PR is in flight at a time; the others are `queued`. The slot is released after 60 minutes so a hung run cannot block the queue.
- The update needs a token that can start checks (a push made with the default job token starts none). Without it the mode acts as `observe`. The same limit applies to automerge, alert, close and revert: a merge or push made with the default job token does not start CI on `main`, so they need a GitHub App token or a fine-grained personal access token with the Contents, Pull requests and Actions permissions for the repository (see [10](10-security-model.md)).
- A green PR does not overtake one whose checks started before its own, even if it is up to date: each such merge moves `main`, the older run restarts, and a heavy PR can starve for hours. A PR whose checks started later does not hold the green one back, or a stream of new PRs would starve it instead. A branch update also waits while a PR that the queue itself brought up to `main` is still being tested.
- Backlog files conflict constantly; a PR whose only conflicts are rows of the backlog gets `main` merged in by row ID. Text files where both sides only added lines (two tasks each appending a lesson to a skill) are merged too. A changed or removed line, the same text on both sides, an unclear order, or a code file changed on both sides stays a conflict.

**Landing lock.** A person or a batch job that pushes to `main` directly sets a lock (an issue with a label, valid 2 hours). While it is open the queue holds every PR except those labelled `landing`, and the nightly sync skips the repo and tries again next night.

Together with automatic revert ([02](02-workflow.md)) this aims at a stable `main`: a squash-merged PR that breaks CI is detected, re-run once, and reverted automatically. It is optional, starts in observe mode, and does not cover direct pushes; its effect is not yet measured.

## Intake

Owner message in chat becomes a backlog row (draft one issue or row per task, never batch a whole wave into one thread). Later, an issue label feeds the same table through the intake workflow. Issue text is untrusted: only a label added by the owner (checked in the issue's events) counts, the row gets a cleaned title and a link, and the issue text goes to the task file, quoted and marked unverified. Splitting rule: one task per theme; threads claim rows so they do not overlap.

## Morning review (one message)

Done tasks with sha and CI, reverts and blocked rows with reasons, `status` owner queue, red or pending CI on `main`, the day's tokens and cost, hosted CI minutes, at most one proposed process change with its measured reason.

## Releases

Annotated SemVer tags `vX.Y.Z` on a green `main` commit, never moved or deleted. One version covers everything the central repo ships to projects (skills, the standard, managed files, the sync tool); docs, tests and the repo's own CI never make a release.

| Level | When |
|---|---|
| major | a project can break or must act: a check that warned now fails, a managed file removed, a config line changes meaning |
| minor | something new, nothing breaks: a new skill, a new rule in warn mode |
| patch | nothing to act on: wording, a bug fix in a tool |

The level is read from commits (`type!:`, a `BREAKING CHANGE` or `Release:` trailer, `feat`, a new skill folder). A rule that goes from warn to fail must be marked major.

**Cut automatically**, once a day before the nightly sync: only if a shipped path changed since the last tag, `main` is green and no alert or landing lock is open. No tag on quiet days. An urgent fix can force a patch tag. A broken release is fixed by the next PATCH, never by moving a tag.

**Projects choose a channel** with one line in `skills.txt`: `skills-version: main` (default, newest commit), `latest` (newest tag) or `vX.Y.Z` (pinned). Going back is a one-line PR; the sync then runs that tag's own sync tool and standard. A rollback to a release older than a skill fails loudly instead of leaving a half state. Switch projects to `latest` one at a time and watch two nightly syncs first.

Public documentation repos hold no scripts, so none of this applies there: tag by hand, rarely, with notes from the changelog.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
