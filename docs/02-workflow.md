# 02 Daily workflow

## One change, start to finish

1. **Claim** the task (factory) so no other session takes it. Claim is a status-only commit pushed to `main` first; the loser gets `TAKEN` and stops.
2. `git fetch origin main && git rebase origin/main`. Read the task row, its task file and only the documents they name.
3. **Tests first** from the acceptance criteria; watch them fail. Then the smallest code that passes. Stay inside the task: something else broken becomes a new backlog row, not a drive-by fix.
4. Run only the failing tests while fixing.
5. Risk change? Add a test that pins the risky behaviour first (see below).
6. One commit with code, tests and a changelog fragment. Rebase onto `origin/main`, then run the **gate** once on that commit: it prints `OK` or the last 60 lines of the failing step. Push to `main`. The push hook refuses the push unless the gate passed on this exact tree; a new commit or amend means running the gate again.
7. At most one blocking CI-verdict call. Green: report and end. Red: fix forward once; still red: revert your own commit, push, mark the row `reverted`. Automatic revert (below) covers only squash-merged PRs: a direct push that turned `main` red is yours to revert. Pending: end with a short brief for whoever collects.
8. Report: task, sha, CI verdict, token line, open questions. End the session. One claim per session.

## Commits

`type(scope): imperative summary`, English, 72 characters or fewer. Types: `feat fix refactor perf test docs build ci chore`. The task ID is the scope (`feat(PX-3): ...`). Repos without a backlog use the area or a finding ID as scope. The body explains why. Trailers: `Task: <ID>` and a session reference. A commit cannot contain its own sha, so records are found with `git log --grep "(<ID>)"`; never push a follow-up commit only to record a sha.

## Risk changes

A change is a risk change when it touches: wire protocol or save format, settings or config schema, CI and workflows, dependencies, architecture (needs a decision record), public release, or more than about 400 changed lines of non-test code. A classifier decides by **path and size only**, it never reads the diff.

- Before first release: self-review, a test that pins the risk (contract, migration, golden file, schema test), push.
- After first release: pull request with label `automerge`; a workflow adds the marker label `risk`; it squash-merges itself on green CI. The marker only feeds the digest and a random audit of merged risk PRs.
- Model review (`/code-review`) is used only for design decisions that no tool can check.

## Review levels

| Level | What | Trigger |
|---|---|---|
| L0 | gate + CI + hygiene workflow (secrets scan, workflow lint, commit subjects) | every push |
| L1 | a test that pins the risk | risk change |
| L2 | model review in the session | design no tool covers |
| L3 | owner decision | canon, money, publishing, irreversible |

## Red main

When CI on `main` finishes red, a workflow opens one issue labelled `alert` and `needs-owner` and closes it when main is green again. While it is open, the gate refuses pushes unless a commit ahead of origin carries a `Fixes-red: <why>` trailer. Your own red push is yours: fix once or revert immediately. Never skip or weaken a test to get green; a quarantine exists only with proof that the test passed and failed on the same commit, a row that fixes it and an expiry; a guard flags deleted tests, removed assertions, new skip markers and `assert True`.

### Automatic revert

Where the project switches it on, the pipeline reverts a change that turned `main` red, without waiting for a person:

1. CI on `main` finishes red for the head commit, and its parent was green. A parent with no finished CI result of its own (collapsed into a batch run) counts as not green: nothing is reverted and a person decides. With batched CI that is common.
2. Before anything else, the failed jobs are **re-run once**. If the re-run passes, the test was flaky: the alert issue gets a comment and a `flaky` label with the link to the first attempt, and nothing is reverted.
3. If the re-run fails in a different check than the first run, a person decides.
4. The failing job is run once more on the parent. Red there too: the change is not the cause, alert only.
5. Otherwise a **revert pull request** is opened for the head commit and merges through the normal queue.

It never reverts a merge commit, a bot commit, a revert, or a commit that is not a squash-merged PR (a person decides those), never opens a second revert for the same commit, and skips a red caused by infrastructure (no runner, quota). The mode is `observe` first (the alert only says which revert it would open), then `on` per project once a week of observe lines shows no wrong call.

## Branches and releases

No pushed branch is left behind: merged PR branches are deleted (automerge does it; by hand otherwise), unmerged work is merged or removed. Releases are annotated SemVer tags `vX.Y.Z` on a green `main` commit and are cut automatically (see [04](04-task-factory.md#releases)); a person only has to act on a major one. Tags are never moved or deleted (deny rules enforce it). Non-release markers use a prefix (`baseline/...`, `archive/...`), never `v`.

## Long jobs: submit and exit

For anything longer than a few minutes (media generation, render, benchmark, sweep, big test batch): batch everything into one job, submit, post the job id, where output lands and a one-line collect brief, end the session. Collection happens in a fresh short session that reads the result summary and the failing tail, never full logs. Failed or hung: write the cause into the project's lessons file, resubmit once with smaller parameters, a second failure goes to the owner.

## Hand-off

At about 100 tool calls, or on the budget warning: push or commit the green slice, write a short handoff file (goal, state, decisions, dead ends, next steps with exact commands, open questions) to the one fixed path that survives the container, set the row `blocked (<what is left>)` or `todo (slice N done: <what is left>)`, end. The next session starts from the file, not from chat history.

## Retro

After a failure, rework, wrong skill or repeated manual step, one real lesson becomes one small committed change in the place that owns it: a test or lint rule beats a `CLAUDE.md` line, which beats a skill paragraph. A lesson without a concrete "do instead" is not saved.

**Same obstacle twice.** A failure, limit or broken check met for the first time may be worked around, but the report names it. The second time, find the cause at once and fix it, or hand it to a separate task; do not work around it again.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
