# 02 Daily workflow

## One change, start to finish

1. **Claim** the task (factory) so no other session takes it. Claim is a status-only commit pushed to `main` first; the loser gets `TAKEN` and stops.
2. `git fetch origin main && git rebase origin/main`. Read the task row, its task file and only the documents they name.
3. **Tests first** from the acceptance criteria; watch them fail. Then the smallest code that passes. Stay inside the task: something else broken becomes a new backlog row, not a drive-by fix.
4. Run only the failing tests while fixing. Before the push, meet the real thing once: code that reads real data, logs or an API is run on a real sample, not only on fixtures you wrote; code that will run under another OS, shell, runner or token is run there, or the report says it was not; where two jobs or sessions can touch one file, row or lock, the concurrent case is tested.
5. Risk change? Add a test that pins the risky behaviour (see below).
6. One commit with code, tests and a changelog fragment. Rebase onto `origin/main`, then run the **gate** once on that commit: it prints `OK`, or the error lines and the last lines of the failing step. The push hook refuses the push unless the gate passed on this exact tree, or on the same change after a rebase (recommended only when the rebase brought in backlog and changelog edits alone, [03](03-gate-and-hooks.md#rebase-after-the-check)); any change of content after that means running the gate again.
7. Check that the claim is still yours ([04](04-task-factory.md#stale-worker); ours warns), then deliver by the [route](#delivery) of the change.
8. After a push to `main`, one blocking CI-verdict call per pushed sha, two per task ([04](04-task-factory.md#ci-verdict)). Green: report and end. Red: fix forward once; still red: revert every commit of the try, newest first, in one push (the change and the failed fix; with a `Fixes-red:` trailer if the alert is already open), mark the row `reverted`. Automatic revert (below) covers only squash-merged PRs: a direct push that turned `main` red is yours to revert. Pending: end with a short brief for whoever collects.
9. Report: task, sha or PR, CI verdict, token line, open questions, at most three lesson lines. End the session. One claim per session.

The order is always: tests, code, risk test, changelog, commit, rebase, gate, deliver.

## Delivery

| Change | Route |
|---|---|
| not a risk change | gate, push to `main` |
| risk change before the first release | a test that pins the risk, gate, push to `main` |
| risk change after the first release | the same, but push a branch and open a pull request labelled `automerge`; the session makes no verdict call and ends; the row stays `in-progress` until the merged commit is green |
| needs an owner decision | do not deliver: set the row `blocked (<reason>)` and add an owner row |

A pull request whose checks are red is not merged. Where the project switches repair on, the dispatcher offers an `automerge` pull request that is red or conflicts for one repair on the same branch ([stuck pull requests](04-task-factory.md#stuck-pull-requests)). Without it nobody is on such a pull request: ours' weekly digest names each `automerge` pull request still open after 24 hours and labels it `needs-owner` where its token may write, and the row stays claimed. Whoever repairs it merges `main` into the branch or opens a new one: rebasing a pushed branch would need a force push. A merged change that turns `main` red belongs to the alert ([red main](#red-main)): where automatic revert is off, the owner or coordinator assigns it.

Where `main` takes only pull requests (a [team with human review](13-enterprise-profile.md)), every change takes a branch and a pull request, a person approves it, `automerge` is not used, and the claim goes to a [claims branch](factory-protected-main.md).

"Released" means a release tag `v*` exists. Ours warns at a direct push of a risk change after that; the route itself is a rule the agent follows.

## Commits

`type(scope): imperative summary`, English, 72 characters or fewer. Types: `feat fix refactor perf test docs build ci chore`. The task ID is the scope (`feat(PX-3): ...`). Repos without a backlog use the area or a finding ID as scope. The body explains why. Trailers on a commit with a task ID: `Task: <ID>` and `Claude-Session: <session link or ID>` ([03](03-gate-and-hooks.md)). A commit cannot contain its own sha, so records are found with `git log --grep "(<ID>)"`; never push a follow-up commit only to record a sha.

## Risk changes

This is the one list; other documents and the skills refer to it. A change is a risk change when it touches:

- wire protocol, save or other stored format;
- settings or config schema;
- CI and workflows, including the gate and hook scripts;
- dependencies;
- permissions;
- architecture (needs a decision record);
- a public release;
- more than about 400 changed lines outside tests, data and docs.

A change that needs an owner decision is not delivered at all until the owner decides ([delivery](#delivery)). The route covers the change to the code. Publishing it, giving someone access or deploying it still needs the person ([14](14-delegation.md#the-table)).

A classifier sees only part of it: it decides by **path and size only** and never reads the diff. The rest is the author's duty to declare.

- Pin it with a test (contract, migration, golden file, schema test), then take its [delivery route](#delivery). Before the first release, review it yourself.
- On the pull request route a workflow adds the marker label `risk`; the PR squash-merges itself on green CI. The marker only feeds the digest and a random audit of merged risk PRs.
- Model review (`/code-review`) is used only for design decisions that no tool can check.

## Review levels

| Level | What | Trigger |
|---|---|---|
| L0 | gate + CI + hygiene workflow (secrets scan, workflow lint, commit subjects) | every push |
| L1 | a test that pins the risk | risk change |
| L2 | fresh-context model review | design no tool covers |
| L3 | owner decision | canon, money, publishing, irreversible |

## Red main

When CI on `main` finishes red, a workflow opens one issue labelled `alert` and `needs-owner` and closes it when main is green again. Each workflow is judged by its newest push run on `main`, on whatever commit that was (runs of the head itself count too, such as a dispatched or scheduled one). So a commit that starts no workflow (`[skip ci]`, path filters) does not hide a red one under it, and a late result of an older commit does not replace a newer one. Cancelled runs and runs of deleted workflow files are ignored. A red run gives way to a later green run of the same workflow started another way (a schedule, a manual dispatch) only if every job that failed ran there and passed. A limit: ours reads the newest 100 push runs, so a workflow that has not run within them is not seen. The alert lists the commits since the last green run (the newest 15), so that whoever fixes it sees the suspect range. A direct push is never reverted automatically: its author fixes or reverts it, and an unclear case goes to the owner. While the alert is open, the gate (set to `red-main: block`) refuses pushes unless a commit ahead of origin carries a `Fixes-red: <why>` trailer. Your own red push is yours: fix once or revert immediately. Never skip or weaken a test to get green; a quarantine exists only with proof that the test passed and failed on the same commit, a row that fixes it and an expiry; a guard flags deleted tests, removed assertions, new skip markers and `assert True`.

**One owner per red `main`.** The session that starts fixing takes a time-limited claim on the alert (ours: 60 minutes); while it is live, another session's push waits, even one that says it fixes the red. The push rule warns by default and can be set to block.

**Flaky tests.** Fix first. A test may be quarantined only with evidence of one green and one red run on the same commit, a backlog row that fixes it and an end date (ours: at most 21 days). It keeps running and is reported as ignored; after the date it fails again. Never skip it, loosen it or rerun until green.

### Automatic revert

Where the project switches it on, the pipeline reverts a change that turned `main` red, without waiting for a person:

1. The commit of the oldest red run that decides the state of `main` is the candidate, and `main` was green before it. "Before" means the runs of its parent and, for a failed workflow the parent did not run (`[skip ci]`, path filters), that workflow's newest earlier run; if a `[skip ci]` commit in between changes code, a person decides. A result that is missing or not finished (collapsed into a batch run) counts as not green. With batched CI that is common.
2. Before anything else, the failed jobs are **re-run once**. If the re-run passes, the failure did not repeat: the alert issue gets a comment and a `flaky` label with the link to the first attempt, and nothing is reverted. The label asks someone to look; a green re-run does not prove that a test is flaky, since a runner, network or setup fault looks the same.
3. If the re-run fails in a different check than the first run, a person decides.
4. The failing job is run once more on the commit it was compared with. Red there too: the change is not the cause, alert only.
5. Otherwise a **revert pull request** is opened for the candidate commit and merges through the normal queue.

It never reverts a merge commit, a bot commit, a revert, or a commit that is not a squash-merged PR (a person decides those), never opens a second revert for the same commit, and skips a red caused by infrastructure (no runner, quota). The mode is `observe` first (the alert only says which revert it would open), then `on` per project once a week of observe lines shows no wrong call.

## Branches and releases

No pushed branch is left behind: merged PR branches are deleted (automerge does it; by hand otherwise), unmerged work is merged or removed. Releases are annotated SemVer tags `vX.Y.Z` on a green `main` commit; who decides what is in [04](04-task-factory.md#releases). Tags are never moved or deleted (deny rules enforce it in sessions that load them). Non-release markers use a prefix (`baseline/...`, `archive/...`), never `v`.

A cloud session that may not delete branches saves unfinished work as files instead of pushing a backup branch: a bundle of the unpushed commits and a patch of the uncommitted changes in the project's shared folder, with a command that restores them.

## Long jobs: submit and exit

For anything longer than a few minutes (media generation, render, benchmark, sweep, big test batch): batch everything into one job, submit, post the job id, where output lands and a one-line collect brief, end the session. Collection happens in a fresh short session that reads the result summary and the failing tail, never full logs. Failed or hung: write the cause into the project's lessons file, resubmit once with smaller parameters, a second failure goes to the owner.

## Hand-off

At about 100 [model calls](06-token-economy.md#what-is-counted) or 266k context (the reminder at 60 only says: finish the step, take nothing new): hand over in this order. 1. Push the green slice with a `Partial: <ID>` line in the commit message (and in the pull request body, if it goes through one), so a green CI does not close the row. 2. Write a short handoff file (goal, state, decisions, dead ends, next steps with exact commands, open questions), one file per task in one fixed folder (`handoffs/<ID>.md`), commit it without the task ID in the scope, so a close job does not count it as work, and push it so that it survives the container. 3. Pause the row as `todo (slice N done: <what is left>)` and end. The pause comes last because it frees the row: the next worker must find the slice and the file already there. Use `blocked (<reason>)` instead of the pause only when the owner has to act. The next session starts from the file, not from chat history. Past the block limit of the [session budget](06-token-economy.md) the order of steps 1 and 2 changes: our gate then refuses a push without a handoff file, so write the file first, run the gate and push. It accepts any non-empty handoff file, including an old one of another task, so check that yours is there.

## Retro

After a failure, rework, wrong skill or repeated manual step, one real lesson becomes one small committed change in the place that owns it: a test or lint rule beats a `CLAUDE.md` line, which beats a skill paragraph. A lesson without a concrete "do instead" is not saved.

**Same obstacle twice.** A failure, limit or broken check met for the first time may be worked around, but the report names it. The second time, find the cause at once and fix it, or hand it to a separate task; do not work around it again. A refusal by a guard or permission rule is not such an obstacle: it is [not worked around even once](14-delegation.md#a-step-is-refused).

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
