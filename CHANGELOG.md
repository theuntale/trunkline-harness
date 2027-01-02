# Changelog

## 1.7.0

A quickstart, and text brought up to date with how the harness works now.

- New [quickstart](docs/quickstart.md): a throwaway repository where a failing check stops a push.
- 03 and other pages: a failed gate shows the error lines and the last 15 lines, not the last 60 lines.
- 02: before a push, code meets the real thing once (real data, the real runner or token, concurrent runs).
- 04 and 12 (new F18): a run that failed in the infrastructure is not a failed try of the task.
- 11: a new rework definition (a fix counts only when it changes the lines of the earlier commit), code apart from graphics, weekly savings indicators. The published table keeps the older definition.
- 07, `skill-improvement` and `session-retro`: a behaviour case from a real failure, a journal of rejected edits, old text, new text and no skill compared, and a mark when the user corrects the agent.

## 1.6.0

How to read the harness, and corrections. Nothing changes in how it works.

- The project is called Trunkline Harness; the repository name, links and plugin ids are unchanged.
- README: a new opening and words people search for; a pointer to BMAD Method for the planning before the backlog.
- 12: every scenario now says how far it has been proven in our own repositories (Specified to Measured), and that a reader cannot verify the levels above Specified. No row is marked Observed or Measured.
- Handoff (the `handoff` and `dev-factory` skills, the rules block, the dispatcher stub): past the block limit the handoff file comes first.
- Red `main` (02): a green re-run does not prove that a test is flaky.
- 03 and 12 (G03, G06): the commit subject rule runs at `check` and in CI, not at push; without the gate script file every command is refused.
- 12 (G01, G03, G04, G08, G09, S01): the rows say where a refusal holds: in sessions that load the hook. The git hook only warns by default, and the guard covers only the command forms it knows.
- 03: a claim of several rows covers all of them, and releasing one drops the record. 04: `add` recognises a repeated command by the task text. 07: `check:` lines and `ci-silent`.

## 1.5.1

Corrections after an outside audit of 1.5.0: texts that promised more than the tools did, and tool behaviour that was fixed since.

- Red `main` (02, 04): the alert and the automatic revert judge each workflow's newest run, so a commit that starts no workflow no longer hides a failure under it. New scenario C10 in 12.
- Backlog (04, 12): one `fail` per claim, so a repeated command counts nothing; a partly refused claim of several rows keeps the others as the session's; stale release pauses a row whose only work is a `Partial:` slice.
- Quartermaster (04): two edits of one field are not compared; the answer line is described.
- Stuck pull requests (04, the dispatcher stub): the command is `repair <PR> --apply`, the dispatcher's `REPAIR` line is shown, and the take is a look and a write, not a lock.
- Handoff (02): past the block limit the handoff file comes before the push.
- Squash merge (04): a `Partial:` line survives only if the squash message keeps it.
- 04: Quartermaster's `edit`, `done`, `block` and `reopen` are in the table of commits that skip CI. 12: S01 says what refuses a force push.
- New in 07: the common settings in `skills.txt` with their defaults.

## 1.5.0

- New in 04: **Quartermaster**, one writer for the backlog. Agents ask it to add, claim or close a task and it makes the change, so two agents that ask for the same task cannot both get it. Optional; we run it in one repository.
- New in 03: a guard for destructive and outward commands (force push, `reset --hard`, `terraform destroy`, `kubectl delete`, `DROP`, publishing). Warns by default, blocks in `on` mode; a script file or an MCP tool gets past it, and repository-level rules and hooks may not load in cloud sessions. 14 no longer calls it unbuilt (09, 10, 12: G08, G09, F17).
- Described what was already running: one owner per red `main`, flaky-test quarantine (02); secret-scan and pre-push modes, risk-without-test warning, sync-only pushes (03); multi-row claims, `reserved:` and `hold:`, sync at once on a new tag (04); check cache (05); lifting the call limit (06); backup instead of a pushed branch (02).
- Corrected: the secret scan warns by default (03, 10); sync stamps are committed (07); "the agent never pushes to `main`" is a setup choice of the business way, not the default (13).

## 1.4.1

- Handing over unfinished work has one order: push the slice with a `Partial: <ID>` line, push the handoff file, then pause the row (02, 04, the `handoff` and `dev-factory` skills, the dispatcher and rules templates). Before, two texts gave different orders.
- New in 04: a red or conflicting `automerge` pull request can be offered for one repair (`repair:`, default `observe`); the weekly digest names those open over 24 hours.
- Stale release writes only with `dispatch: on`. A record on the claims branch no longer comes back after the row changed twice. The repair of a row blocked by three failures is not refused.
- 03: past the call limit the handoff file stays writable.
- 04: the red-`main` alert judges only the current head; "not applicable" does not satisfy an acceptance that names a test; a late green of an older commit no longer closes a task that was reverted since; a missing workflow run can be set to hold the verdict.
- 11: confirmed green among all commits next to the first-try rate, the length of the 26-28 December window, and the run that the record of 40 does not account for.
- 04, 01: the dispatcher can stop taking new tasks while too many pull requests are open (`queue-max`).
- 12: new scenarios F12-F16, C09, H03, H04; F04 and F10 follow the new order.

## 1.4.0

- New [document 14](docs/14-delegation.md): what the agent may do alone, with a check, or not at all; how strong each control really is; when it must stop, and how it asks; a refused step, a leaked secret, damage outside the repository, undoing what Git does not undo, a text that tries to instruct the agent; new automation starts in observe.
- The rules block, `dev-factory` and `engineering-standard`: ask before a step that cannot be undone, gives more access or leaves the project; a refusal by a guard is never worked around.
- Documents 02, 03, 09, 10, 12 (D01-D04), 13 and the README link to it.
- Document 04 says why the backlog is a file and not GitHub Issues, and when issues are the better choice.
- New [document 15](docs/15-why-different.md): the choices where this harness does not do the usual thing, each with its reason and when to choose otherwise.
- Document 07: the measured reasons for copies of skills instead of a plugin.
- Document 11: a short section on agent traces: what is collected, how it relates to the metrics, and what is not covered.
- Fixed: the "stuck" signal figures (03, 11, article 04) said a person had checked the signals. A model labelled them, on the logs the counting was tuned on.
- Document 13: a company keeps its own tracker as the only queue; what Jira, Azure DevOps and GitHub Issues give for a claim. A recommendation, not built.
- Deployment, data deletion, publishing, money and access are still held by instructions only. The optional guard for such commands is a prompt and a recommendation; we have not built it.

## 1.3.0

- Use in a business: new [document 13](docs/13-enterprise-profile.md): pull requests with human approval, first week, what paid plans add, data and the model provider, stop and restore. A design to pilot; it has not been run with a team.
- Protected `main`: an option that keeps task claims on a separate branch ([specification](docs/factory-protected-main.md), F11). Tried against a local Git server only.
- `dev-factory`, `engineering-standard`, `handoff` and documents 02 and 04 now say what changes where `main` takes only pull requests.
- README "Who it fits" and article 05, with its picture, separate what is proven, what is designed for and what fits poorly.
- `SECURITY.md`: use GitHub private vulnerability reporting where the button is there, else ask for a private channel.

## 1.2.1

- README: a section for reviewing the repository: how it works, reading order, claims and how to check them, what reviewers look for, deliberate choices, known limits.
- New `SECURITY.md` and `CONTRIBUTING.md`.
- README: an animated overview of one task, and a short paragraph of measured results. Metrics: a day-by-day table and chart, and a table of mistakes and the rules they produced. Article 01: CI and red-`main` figures recounted per commit over the whole period.
- CI: a narrowed run is scoped from the last green run on `main`, not from the parent commit (C06).
- Stale release frees only undelivered claims and only lists under `dispatch: off` (F09). `--stale` needs no `--apply`.
- Failed tries: `close` also runs on a red CI; what is counted and what is not.
- After a failed fix the whole try is reverted, newest first (R01).
- Partial work: pause first, then push (F10).
- A workflow without a run: a warning in the verdict and at close (C07).
- Commits that skip CI: separate contracts for status, intake and tidy commits, and what audits them (and what it can miss).
- Handoff: the file itself is committed and pushed, and read from the named branch (H02).
- `dev-factory` requires the BF-v1 columns only; acceptance may live in `Details` or the task file.
- Commit trailers `Task:` and `Claude-Session:` named in the rules block and the skills.
- Undo: what a revert removes and what needs its own cleanup. README: what each skill needs from your project.

## 1.2.0

- Factory: claim-commit contract; a worker whose claim went stale checks ownership before push and close (we run a warning before the push; the check at close is a recommendation); retry limit, the third failed try blocks the row with a reason.
- Gate: rebase after the check; how to stop an agent from weakening its own checks, with rulesets and their plan limits (recommendations).
- Recovery: the landing lock described as a hold sign, not a mutex; what a red-`main` alert should list.
- Risk changes: one list, which the other documents and skills refer to.
- `dev-factory`: a finished session is not a finished task.
- Security: independent acceptance for authentication, authorisation, migrations, infrastructure as code, CI and secrets (advice).
- Metrics: cost per accepted task, retries and rework included (recommendation).
- New document 12 Conformance: scenario, expected behaviour, how to test, what to look at from outside.
- Delivery: a route per kind of change; a risk change after the first release goes through a pull request. One order of steps everywhere.
- CI verdict: a table of verdicts; a missing run is never success; one blocking call per pushed sha, two per task.
- Factory: allowed row status transitions; close conditions, so that a reverted or partly done task does not close; releases: who decides what.
- Landing: described as best effort between the check and the merge.
- Handoff: one file per task in one folder.
- Budgets: a call is one model call; 60 means finish the step, 100 means hand off.
- Security: every control marked as prose, warns, detects, blocks or recovers. CI standard: which rules exist only for a few shared runners.
- Conformance: stable IDs, grouped, with new scenarios for close, verdicts, landing and handoff.
- Contradictions removed across the documents, skills and templates.

## 1.1.0

- Skills: eight process skills as text in `plugins/harness-core`, installable through a plugin marketplace file. The catalog links them.
- Templates: two subagent definitions (search and blind judge); the rules block gained the obstacle, lesson, long-job, skill-per-task and release-tag rules.
- Context limits of the budget hook: reminder at 200k tokens, hand off at 266k.
- Workflow: the same obstacle met twice is fixed at its cause, not worked around again.
- Queue: a green PR no longer overtakes one whose checks started earlier, and newer pending PRs no longer hold it back. Pure additions on both sides of a text file are merged.
- CI standard: warnings W15 (`continue-on-error` without a reason) and W16 (a scanner step that cannot fail).
- Fixes: `dev-factory` runs the gate after the commit and rebase; skill catalog rows match the published skills; unused skills are archived after asking, not deleted; a partial task is `todo (slice N done: ...)`.

## 1.0.1

- Gate: a dirty working tree fails the check; a defaults table for the push hook (input and output, what counts as a push to `main`, patch-id, stamp, secret files); missing-script and timeout behaviour of hooks; secrets scan step; definitions of `risk` and `verify`.
- Adopting: prompts for the deny list and the CI verdict; `close` in the factory prompt; more gate tests.
- Automatic revert: what happens without a CI result on the parent, and that direct pushes are not covered.
- Security: token permissions by job; limits of the guards the agent can edit; intake as untrusted input.
- Dispatcher stub includes the CI verdict step. Task template no longer enables the CI standard at once.
- Terms table, corrected rework definition, smaller wording fixes.

## 1.0.0

- First tagged release.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
