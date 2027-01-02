# 04 Task factory

A factory is a pipeline where agents take tasks from a queue and deliver verified changes to `main` without a person approving each step. The person is on the loop, not in it. A team that keeps human review uses [pull requests](13-enterprise-profile.md) instead. It is "dark" for code (deterministic gates instead of human review) with three human touchpoints: goals, owner decisions, the morning review.

Not a factory: media production, publishing and anything the owner must confirm per item. A project marks that with `lane: content`; the dispatcher never takes such rows.

## Backlog

A table in the repo, one format everywhere: [BF-v1](backlog-format.md). Row order is queue order; an optional `Priority` column overrides it. `docs/tasks/<ID>.md` holds details. Done rows move to an archive file; an ID lives in exactly one file. Fragments (`changelog.d/`) keep changelog edits out of the contended backlog file; a `close` and `tidy` step folds them in with the sha.

### Why a file, not GitHub Issues

- An agent reads every task from its checkout, with no API call and no token.
- The task, the code and the check live in one Git history, and `close` links them by script.
- The claim is a push, so the second taker is refused. Adding an assignee to an issue does not refuse a second one.
- In a public repository anyone can open an issue; the file changes only through someone with write access.

The price: every task shares one file, so edits conflict (hence `sync`, fragments and the merge of rows by ID below), and claims add bookkeeping commits to the history. Issues are the better home when a team of people needs discussion, notifications and assignment. Here they stay an entrance: an issue with the owner's label becomes a row ([intake](#intake)). A company with its own tracker: [13](13-enterprise-profile.md#your-tracker-stays-the-source-of-truth).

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
| `claim <ID> --by <thread>` | pushes a status-only commit marked `[skip ci]` to `main` before work: `CLAIM: OK`; second taker gets `TAKEN`; second claim in a session gets `REFUSED one task per session` (up to three rows named in one call count as one task; the call is not all or nothing: if one row is `TAKEN`, the others stay claimed) |
| `sync` | fetch + rebase; a conflict confined to backlog rows keeps the local row and re-applies the claims on main; any other conflict aborts |
| `release <ID>` / `--stale` | back to `todo` (dead thread); stale = older than `claim-ttl` (6 h). `--stale` frees undelivered work and pauses a row with only a partial slice ([below](#stale-claims)) |
| `fail <ID>` | count one failed try; the third blocks the row ([retry limit](#retry-limit)) |
| `pause <ID> --remaining "..."` | usage limit hit: record what is left and free the row. The last step, after the slice and the handoff file are pushed |
| `repair <PR> --apply` | take the one repair attempt of a [stuck pull request](#stuck-pull-requests); a later taker gets `TAKEN`; without `--apply` it only reports |
| `ci [sha] [--wait]` | [verdict](#ci-verdict) over **every** push workflow of the commit: exit 0, 1 or 2. `--wait` blocks silently for the p90 recorded duration x1.25+1, capped by `ci-max-wait` (default 9 min); a superseded cancelled run on a collapsed main sha reports the batch run |
| `lint [--changed]` | acceptance lint for open `auto` rows |
| `format` | BF-v1 check |
| `status [--json]` | counts per status, owner queue, READY rows per executor, dispatch decision; JSON feeds a dashboard |
| `close <sha>` | marks a claimed row done when the [close conditions](#close) hold; note records both shas. A red task commit does not strand the row once main is green again |
| `dispatch` | the unattended gate, below |
| `automerge`, `alert`, `branches`, `owner-digest`, `audit`, `minutes`, `watchdog` | CI-side jobs, below |

### Row statuses

| From | To | When | Claim |
|---|---|---|---|
| `todo` | `in-progress` | `claim` | taken |
| `in-progress` | `in-progress` | pull request open, or CI pending | kept |
| `in-progress` | `done` | `close`, all [conditions](#close) hold | ends |
| `in-progress` | `todo` | `release`; a stale claim with nothing delivered, or only a `Partial:` slice; `pause` after a finished slice (`todo (slice 1 done: ...)`) | ends |
| `in-progress` | `blocked` | owner decision needed; third failed try | ends |
| `in-progress` | `reverted` | the worker took its own change back | ends |
| `blocked` | `todo` | the owner answered or removed the blocker | none |
| `reverted` | `todo` | the owner or coordinator decides to retry; `fails` is kept | none |

`done` is final: a later revert or defect is a new row. A row with an open pull request holds a `wip` slot (except a [stuck one](#stuck-pull-requests) that was given up); a row whose commit is on `main` and only waits for CI does not.

### Stale claims

`release --stale` frees a claim when nothing was delivered. It keeps and lists a row that has a commit on `main` since the claim (unless reverted) or an open pull request that names it in the title or a `Task:` line. When `main` or GitHub cannot be read, it releases nothing. It writes only with `dispatch: on`: with no line, `off` or any other value it only lists, and `release <ID>` still frees one row by hand.

A session that dies after it pushed a `Partial:` slice and before it paused the row does not leave it stuck: when that slice is the only work since the claim, stale release does the pause itself (`todo (paused: ...)`, with the slice's sha). An open pull request that names the row still keeps it.

### Stuck pull requests

A red or conflicting `automerge` pull request holds a `wip` slot while no session works on it. The setting `repair: observe|on|off` (default `observe`, a note under the dispatch verdict) covers open pull requests labelled `automerge` that name an open row in the title, come from a branch of the same repository and have had no CI activity for an hour. With `on`, the dispatcher offers one before any new row, even when `wip`, `cap` or the queue limit is reached. The session runs `repair <PR> --apply`, which looks for a marker comment and, finding none, writes one, so that a later session does not take the same pull request. The look and the write are two calls, not a lock: two sessions started at the same moment can both pass, and one dispatcher per project makes that unlikely. The session fixes the same branch without a force push and ends. If the pull request is still stuck after that push, or nothing was pushed within `claim-ttl`, the row stops holding a slot, the automerge job labels the pull request `needs-owner`, and the queue goes on. A draft, a fork or a pull request without the label is not offered.

### CI verdict

| Verdict | Exit | May the row close |
|---|---|---|
| success | 0 | yes |
| not applicable: the path filters prove that no workflow applies to the commit | 0 | yes |
| failure | 1 | no |
| pending, including **no run found yet** | 2 | no |
| cancelled (superseded run: look at the newer sha, do not revert) | 2 | no |
| blocked (jobs never got a runner: quota or billing, not your code) | 2 | no |
| unknown (API not readable) | 2 | no |

"Not applicable" says only that CI had nothing to run. It does not satisfy an acceptance that names a test: that test still has to have run somewhere, so a task whose acceptance is a test needs a workflow that runs it. Ours does not check the acceptance at close; the worker does.

The absence of a run is never success. A run can be missing because the filter skipped it, because it is not registered yet, because the workflow is disabled or waits for approval. Only the first is "not applicable", and only when the tool can show it from the filters and the changed paths. That proof is a recommendation: ours reports no run as pending. Ours judges the runs it finds, and warns, in the verdict and again at close, when a push workflow without a path filter has none. By default the warning does not block; a setting (`ci-silent: pending`) makes such a missing run hold the verdict and the close as pending. Workflows with a path filter are covered by neither.

A session makes one blocking `--wait` call per pushed sha and at most two per task: one for the change, one for the fix. The push that reverts gets none; the close job and the red-`main` alert watch it.

### Close

A row closes only when all of these hold for a commit on `main`:

- a task commit made after the latest claim of the row is on `main`;
- the change is still there: no later commit says `This reverts commit <sha>` for it, or that revert was reverted again;
- the row was not paused, blocked or marked `reverted`;
- the task commit does not mark the row as a partial slice: a `Partial: <ID>` line keeps it open unless a `Closes:` trailer names it;
- the acceptance check passes (the named test or file exists and CI ran it; ours leaves this to the worker);
- CI of a commit that contains the change is green.

Being an ancestor of a green commit is not enough: a reverted commit stays an ancestor. Ours looks for a `git revert` of the task's commits since the latest claim, and keeps a paused or partial row open unless a commit names it in a `Closes:` trailer. It also looks for reverts on `main` newer than the commit whose CI it is judging, so a late green of a commit that was reverted afterwards does not close the row; a re-landed change closes on its own green CI. A limit: only a `git revert` message is recognised, within a few hundred commits.

| Case | Result |
|---|---|
| squash merge | the squashed commit carries the task ID; branch shas are not on `main` and are not used. A `Partial:` line survives only if the squash message keeps it: set the repository's default squash message to the commit messages (ours; our automerge sets no message of its own) or to the pull request body with the line in it. With a blank message the line is lost and a green CI closes the row |
| several commits of one task | all must still stand; if one is reverted, the row stays open until it is fixed forward |
| fix forward after a red commit | a later green `main` closes the row |
| partial work | push the slice with a `Partial: <ID>` line, push the handoff file, then pause. The line keeps the row open on a green CI; the pause frees it for the next worker. A red slice still counts as a failed try |
| part of a change removed by hand | not detected from history; the worker marks the row `reverted` or pauses it |

Two settings keep a row out of the queue without changing its status: `reserved: <ID>` (a thread started by hand owns it, and can still claim it) and `hold: <ID> <reason>` (it waits for a date, the owner's machine, another repository or a decision).

### Claim lock

The `in-progress` status is the first commit on `main`. Because the push is the lock, two dispatchers cannot start the same task and no database is needed. Where `main` takes only pull requests, the same lock can live on a [claims branch](factory-protected-main.md). `wip: N` caps claimed rows at once (default 1: trunk), `cap: N` caps claims per UTC day (default 4).

### Commits that skip CI

Some bookkeeping goes to `main` marked `[skip ci]`. Each kind has its own contract:

| Commit | May change |
|---|---|
| status (`claim`, `release`, `pause`, `fail`, `close`; `done`, `block` and `reopen` through [Quartermaster](#one-writer-for-the-backlog-quartermaster)) | backlog files only, and only the status of one row |
| edit (Quartermaster) | backlog files only: task, acceptance, priority, depends or tag of one open row |
| intake | one new row with a new ID, and its new task file; no existing row |
| tidy | changelog fragments folded into the changelog, done rows moved to the archive unchanged |

Build each from the latest `main` plus that one edit, never from the working tree. Such a push starts no workflow, so nothing checks it at that moment. Ours has two looks, both for code, CI and harness files only: the gate warns before the push, and the alert job, when a later CI run of `main` finishes, reads the newest 20 commits and opens an issue for a marked one. That second look can miss a commit (no later run, or more than 20 commits since), and neither look compares a commit with its contract. Recommendation: check the contract before the push, and let a scheduled job read every marked commit since its last pass.

### Stale worker

The claim lock stops a second start, not a late finish: worker A hangs, its claim goes stale, worker B takes the row, then A wakes up and pushes. Let the claim note carry a session ID, and before every push and `close` fetch `main` and compare: the row must still be `in-progress` under your ID. If it is not, stop: no push, no close, report what you have. The one exception is the repair of a row that three failed tries have just blocked ([retry limit](#retry-limit)). Ours is narrower: it compares the claim before a push and warns (it can be set to refuse); `close` does not compare. A check followed by a push leaves a short window; the non-fast-forward refusal and a rebase that shows the changed row cover most of it.

### Retry limit

A task that keeps failing must not return to the queue forever. The row status carries `fails: N`, which `claim`, `release` and `pause` keep and `close` clears. `close` also runs on a red CI and counts one try for each open row the red commit itself names, whether or not a green run ever follows. Every counted commit is recorded, so a rerun or a repeated event adds nothing. `fail <ID>` counts a worker that gives up or a change that was reverted, and adds nothing when a red commit of the same claim is already counted, or when the row already counts a failure and has not been claimed since (one try is one claim, so a repeated command is harmless; a second red commit of the same claim is recorded but does not raise the count). Not counted: a run that failed in the infrastructure (a lost runner, a job that never started, a failed checkout or setup step), and a commit whose run was replaced by a newer push. Where the jobs of a run cannot be read, it counts. A limitation: a red inherited from somebody else's earlier commit is counted too. After two failures the next session gets the strong model; the third sets the row `blocked (<reason>)` for the owner. The third failure must not lock out the repair: the session that caused it still has to fix or revert. Ours lets a push through the ownership check for a row blocked by failed tries when every new commit naming the row is a revert or carries `Fixes-red:`; any other commit is reported as for any lost claim. A pause and a stale release are not counted; ours also names a row claimed three or more times without finishing, as a warning. Recommendation: count a stale release too, or a task that kills its session is retried without limit.

## One writer for the backlog (Quartermaster)

**Quartermaster** is the task broker for the backlog. Agents ask it to add, claim or close a task, and it makes the change for them, so two agents that ask it for the same task cannot both get it. Changes to different rows, or to different fields of one row, are all kept; two edits of the same field are not compared, and the later one wins. Optional, off by default (`backlog-writer: actions`); we run it in one repository so far, and have little record of it.

- **How it runs:** the session starts a CI workflow on `main` with the command as data (never pasted into a shell line). The workflow reads the backlog from the latest `main`, applies one change and pushes one `[skip ci]` commit. The session waits for one answer line: `BACKLOG: OK`, `BACKLOG: REFUSED <why>` or `BACKLOG: PENDING` with the command to ask again. `OK` says what was done (`added X-12`, so the new ID comes back here). For `claim`, `release`, `pause` and `fail` the factory's own verdict follows, one per row joined by ` / `; so `REFUSED` on a call that named several rows does not mean that nothing changed.
- **Why a lost race is safe:** the push is never forced. The loser reads `main` again and decides again, so the second claim of a row gets `TAKEN`. There is deliberately no CI concurrency group: GitHub keeps only one pending run per group and would drop commands.
- **Commands:** add a row (next free number of its series), edit, done, block, reopen, claim, release, pause, fail. Sending a command again does not apply it twice (an `add` is recognised by its task text: the same text returns the row that already has it); for `fail`, one try is one claim ([retry limit](#retry-limit)). A partly refused claim of several rows leaves the other rows claimed and recorded as the session's; release what you will not do.
- **Checks:** one known command and a valid task ID, a unique ID across backlog and archive, one-line cells without `|`, a checkable acceptance on `auto` rows, and `--owner-answered` to close or re-tag the owner's rows (the agent passes that flag, so it is an instruction, not proof).
- **What it is not:** a lock on the file. The `close` and `tidy` jobs still write rows themselves, and whoever can push can still edit by hand. Whoever can start workflows can send commands.
- **Cost and limits:** every command is a CI run and waits for a free runner (about 25 seconds in our trial; hosted minutes count). It cannot work where `main` takes no push; use the [claims branch](factory-protected-main.md) there. Remove the line to switch back.

## Worker protocol

Run in this order, exactly once per session: claim; sync; read row and named docs; tests first; smallest change; risk test; changelog fragment; commit; rebase; gate; check the claim is still yours (recommendation); deliver by the [route](02-workflow.md#delivery); after a push, the CI verdict; report; end. The detail is in [02 Daily workflow](02-workflow.md). Mid-task design questions: implement the documented default as data marked Proposed if there is one, else stop, add a `design` or `needs-owner` row and set the task `blocked (<reason>)`.

## Dispatcher

A scheduled routine (one per project, a stub prompt pasted once; logic lives in the repo) starts a fresh session. The session runs [`release --stale`](#stale-claims), then `dispatch`:

- `DISPATCH: SKIP (<reason>)`: print it and stop. Skip reasons in order: kill switch off (default), quiet hours, content lane, usage-limit pause cooling down (default 5 h), then (with `repair: on`) a [stuck pull request](#stuck-pull-requests) is offered, else: too many open pull requests (more than `queue-max` that are not drafts; off without the setting, and passed when GitHub cannot be read), wip reached, daily cap reached, nothing ready (needs-owner, design and local rows are never taken).
- `DISPATCH: GO <ID> <title> model=<m> rules: ...`: claim, do the task, deliver it by the [route](02-workflow.md#delivery) of the change (the dispatcher does not choose it), end the session. The next run takes the next row in a fresh session.
- `DISPATCH: GO <ID> REPAIR PR #<n> (branch <name>: <why>) model=<m> ...` (only with `repair: on`): take it with `repair <n> --apply` (`TAKEN`: stop), fix that branch without a force push, run the gate, push, end. No new row.

Templates: [templates/dispatcher-stub.md](../templates/dispatcher-stub.md). A single-machine cross-repo variant decides for all repos in one pass and adds a usage-limit check and a local-model route; it prints `START <ID>`, `PAUSED (limit)`, `LOCAL <ID>`, `SKIP (reason)` and is dry-run by default.

Failure modes: usage limit (row paused, cooldown), overlapping runs (loser gets TAKEN), dead session holding a claim (stale release after TTL, unless it delivered a finished change), [stale worker](#stale-worker) waking up, a task that fails again and again ([retry limit](#retry-limit)), red CI after push (same session fixes or reverts; red main opens an alert), routine cannot clone the repo (session fails to start; check in a pilot).

## CI-side automation (all deterministic, no model)

| Job | Trigger | Does |
|---|---|---|
| automerge | label `automerge`, workflow_run | squash-merges a PR when every workflow on its head is green and (with landing on, below) its head already contains `main`; deletes the head branch. With `repair: on`, labels `needs-owner` a PR whose one repair failed |
| alert | CI on main finishes red | one issue per incident, closed when green; scheduled workflows get their own alert issue. It judges each workflow's newest run, not only the head of `main` ([red main](02-workflow.md#red-main)) |
| close | CI on `main` finished | `close <sha>`: green closes the rows, red counts a failed try |
| branches | schedule | sweeps merged and closed PR branches |
| main guard | push | force pushes and merge commits open an issue |
| audit (weekly) | schedule | lists waste: timeouts, duplicate runs of one sha, branch pushes, cancelled share over 25 %, hosted minutes, heavy CI on docs commits, queue p90 |
| owner digest (weekly) | schedule | one standing issue with every `needs-owner` row and issue across repos, the KPI table, `automerge` PRs not merged after 24 hours, PRs with neither `automerge` nor `needs-owner`, and a risk audit |
| intake | issue label | turns issues into backlog rows (one issue per task) |
| token watch, CI history | schedule | store daily numbers for the dashboard |

The risk audit takes three random merged `risk` PRs of the week (seeded by ISO week, skipping those audited), applies rule-based blind findings (`blocker`, `warn`, `info`) as digest lines; a blocker (red CI on the merge commit, or a later revert) opens a `needs-owner` issue. It reports only.

## Landing: `main` only moves to a tested state

Without branch protection (not available on every plan), many PRs that were green against an old `main` can merge and break it together. The landing rule narrows this per project (`landing: observe|on|off`, `observe` first). It is best effort: the check that a head contains `main` and the merge are two calls, so a direct push can move `main` between them, and CI on `main` is what catches that.

- A green PR is merged only when its head **already contains the current `main`**. A PR that is behind gets its branch updated and its CI runs again on that state.
- One PR is in flight at a time; the others are `queued`. The slot is released after 60 minutes so a hung run cannot block the queue.
- The update needs a token that can start checks (a push made with the default job token starts none). Without it the mode acts as `observe`. The same limit applies to automerge, alert, close and revert: a merge or push made with the default job token does not start CI on `main`, so they need a GitHub App token or a fine-grained personal access token with the permissions listed in [10](10-security-model.md#tokens-for-automation).
- A green PR does not overtake one whose checks started before its own, even if it is up to date: each such merge moves `main`, the older run restarts, and a heavy PR can starve for hours. A PR whose checks started later does not hold the green one back, or a stream of new PRs would starve it instead. A branch update also waits while a PR that the queue itself brought up to `main` is still being tested.
- Backlog files conflict constantly; a PR whose only conflicts are rows of the backlog gets `main` merged in by row ID. Text files where both sides only added lines (two tasks each appending a lesson to a skill) are merged too. A changed or removed line, the same text on both sides, an unclear order, or a code file changed on both sides stays a conflict.

**Landing lock.** A person or a batch job that pushes to `main` directly sets a lock (an issue with a label, valid 2 hours). While it is open the queue holds every PR except those labelled `landing`, and the nightly sync skips the repo and tries again next night.

The lock is a hold sign for the queue, not a mutex: two writers can both see it absent. What protects a merge is narrower: one automerge job per PR branch at a time, and a merge call that names the head commit it checked, so a head that moved is refused. Jobs for two different PRs can still overlap; CI on `main` is what catches that.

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

| Step | Who |
|---|---|
| the level of a change | its author, in the commit |
| cutting a tag, major included | automation, where the project has a release job |
| acting on a major release (a pinned project moves, a failing check is fixed) | a person |
| publishing outside the project (public repository, announcement) | the owner |
| a broken release | the next PATCH, never a moved tag |

The release job runs once a day before the nightly sync and tags only if a shipped path changed since the last tag, `main` is green and no alert or landing lock is open. No tag on quiet days. An urgent fix can force a patch tag. A new tag starts the sync at once; the nightly run is the backstop.

**Projects choose a channel** with one line in `skills.txt`: `skills-version: main` (default, newest commit), `latest` (newest tag) or `vX.Y.Z` (pinned). Going back is a one-line PR; the sync then runs that tag's own sync tool and standard. A rollback to a release older than a skill fails loudly instead of leaving a half state. Switch projects to `latest` one at a time and watch two nightly syncs first.

Public documentation repos hold no scripts, so none of this applies there: tag by hand, rarely, with notes from the changelog.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
