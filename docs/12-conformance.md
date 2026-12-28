# 12 Conformance

One table of what a working harness must do. **How to test** changes things: use a throwaway repo. **From outside** is read-only: what someone auditing a repository can look at, and it shows that a mechanism exists, not that it works. **Run** means we run this behaviour and it stops or does the thing; **run: warns** means we only report it and the action goes on; **advice** means a recommendation we do not claim to have. A note in brackets says what is narrower than the row. An ID is stable and never reused, so a report or a test can name it.

## Gate

| ID | Scenario | Expected behaviour | How to test | From outside | Status |
|---|---|---|---|---|---|
| G01 | Check fails | no stamp, push refused | break a test, run `check`, push | hook in the agent settings calls the gate; a test for the refusal exists | run |
| G02 | Rebase brings new code after the check | the gate runs again before the push | check, let `main` change a source file, rebase, push | what the push hook compares: tree only, or patch-id and the new base files | run: warns (backlog and changelog files do not count; can be set to refuse) |
| G03 | Commit reworded after the check | subject and trailer rules run again at push | check, amend the message to a bad subject, push | a test for the refusal; the hook calls the commit checks | run |
| G04 | Committed content changes after the check | no push until the gate runs again | check, commit another change or amend a file, push | the stamp holds a tree hash | run |
| G05 | Check hangs | a time limit ends it, no stamp, push refused | make the check sleep past the limit | a time limit around the check command in the gate's code | advice (the limit) |
| G06 | Gate script or interpreter missing | `git push` refused, other commands run | hide each in turn, try `push`, `ls`, `commit` | the hook command tests for both before it calls them | run |
| G07 | Agent weakens its own check | judged by the version on `main` | in one change break the code and relax the check | where the workflow takes its scripts from; rulesets on `main`; token permissions | advice (we only label a pull request that edits its checks) |

## Factory

| ID | Scenario | Expected behaviour | How to test | From outside | Status |
|---|---|---|---|---|---|
| F01 | Two sessions claim one row | exactly one gets it | claim the same row from two clones | the claim is a push to `main`; a test for the lost race | run |
| F02 | Stale worker wakes up | no push, no close | release and re-claim its row, then continue the first session | an ownership check in the code before push and `close` | run: warns (before a push, not at `close`; can be set to refuse) |
| F03 | Change reverted, `main` green | row not closed | claim, commit, `git revert`, push, `close` | the close code looks for a later revert | run (needs a `git revert` message) |
| F04 | Partial work, CI green | row stays open with what is left | commit one slice, pause the row, `close` | `todo (slice N done: ...)` rows | run (for a paused row) |
| F05 | Risk change after the first release | a pull request, not a direct push | tag `v0.1.0`, change a workflow, push | a risk rule in the gate; merged `risk` pull requests | run: warns (at the push) |
| F06 | Claim commit carries something else | refused | add a code change to a `[skip ci]` commit and push | `git log` of `[skip ci]` commits: files outside the backlog | run: warns (before the push, and an alert issue afterwards) |
| F07 | Task fails three times | row `blocked` with a reason | `fail <ID>` three times | rows with `fails:`; the code that blocks | run |
| F08 | Dead session holds a claim | released after the time limit | set the limit low, claim, stop the session | age of `in-progress` rows | run |

## CI verdict and landing

| ID | Scenario | Expected behaviour | How to test | From outside | Status |
|---|---|---|---|---|---|
| C01 | No run registered yet | pending, never success | ask for the verdict right after a push | what the verdict tool returns for a sha with no runs | run |
| C02 | Commit the path filters skip | not applicable, only with proof from the filters | push a docs-only commit, ask for the verdict | the tool reads workflow filters | advice |
| C03 | One workflow of several failed | failure | make one of two workflows fail | the tool reads every run of the sha | run |
| C04 | First push red, the fix red too | one verdict call each, then revert | push a failing change, then a failing fix | `Revert` commits after red runs | run (the limit on calls blocks; the revert is an instruction) |
| C05 | Red CI on `main` | one alert issue, closed on green; row not closed | push a red commit, then fix it | alert workflow; alert issues against red runs in CI history | run |
| L01 | `main` moves before the merge | the branch is updated and checked again; a direct push in the last window is caught by CI on `main` | with landing on, merge one PR while another is green | merge job compares the head with `main` | run |

## Sessions, sync and export

| ID | Scenario | Expected behaviour | How to test | From outside | Status |
|---|---|---|---|---|---|
| H01 | Two sessions hand off at once | both files survive | write a handoff from two task sessions | one file per task in the handoff folder | advice (ours is only a naming rule in the handoff instructions) |
| S01 | Force push | refused locally; if it lands, an alert opens | `git push --force` in a hooked and a hookless session | deny rules; a CI job on forced pushes; past alert issues | run |
| S02 | Session past 200 calls | only git and harness tools; a handoff exists | run a long session | a `PreToolUse` budget hook; handoff files | run |
| S03 | Synced skill copy edited | `sync --check` fails | edit the copy | CI runs the check; history of the copied folders | run |
| S04 | Private data in an export | export blocked | add a listed term, export | the scan step in the export; an empty term list must block | run |

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
