---
name: dev-factory
description: "Run backlog tasks unattended with AI coding agents: claim one row, test first, pass the gate, push, take the CI verdict, close or revert. Use when asked to take or implement a backlog task by ID, dispatch the next task, write a task row or close a factory session. Not for planning or design work."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/trunkline-harness"
---

# Task factory

The owner sets goals and answers questions; agents do the tasks under checks that do not depend on the agent's opinion. One task, one session.

## What the project must have
A backlog table with the columns ID, Task, Depends, Tag and Status (Priority, and Acceptance or Details, are recommended), one check command that prints `OK` or a failing tail (the gate), and a CI verdict you can read per commit. If one is missing, say which and stop: do not simulate it. The commands below (`claim`, `verdict`) are whatever the project built for them.

## Who decides
| Owner | Factory |
|---|---|
| goals, order, daily cap | picking the next ready `auto` row |
| rows tagged `needs-owner`: money, publishing, licences, hardware, secrets, anything irreversible | code, tests, CI, refactoring, docs of what was built |
| publishing releases outside the project | one fix forward, or a revert of the whole try |

## Work one task
Where `main` takes only pull requests (claims on a separate branch), never push to `main`: claim as usual, work on a branch, open a pull request with the task ID in the title, leave approval and merge to a person. The row closes after the merge and green CI. Steps 5 to 7 below then apply to the pull request.

1. Claim the row before any work. A claim is a pushed status change, so a second session sees it and gets refused. Refused, or a dependency not done: stop and report, change nothing.
2. Bring the branch up to date. Read the row and only the documents it names. Looks bigger than about two days: stop and propose a split.
3. Take the acceptance criteria from the Acceptance or Details cell, or from the task file; if there is nothing a test or command can check, set the row `blocked (no acceptance)` and stop. Write the tests from them first and see them fail. Then the smallest change that passes. A risk change (the list `engineering-standard` points to) gets a test that pins the risk. For authentication, authorisation, migrations, infrastructure as code, CI and secrets, it is recommended to ask for acceptance by someone who did not write the change; if nobody can give it in this run, say in the report that it was not independently accepted.
4. While fixing, run only the failing tests.
5. One commit with the changelog line, task ID in the scope, trailers `Task:` and `Claude-Session:`. Bring it onto the latest default branch, then run the gate once: it must print `OK`. Check that the row is still claimed by you, here and again before closing; if another session holds it, stop without pushing or closing. Push only as "gate passes, then push", never joined with `;`. A risk change after the first release goes through a pull request labelled to merge itself: report it and end, the row stays claimed.
6. After a push, read the CI verdict for your commit: green, red or pending. One blocking command with a time limit per pushed commit, two per task at most; never poll in a loop. No run found means pending, not green.
7. Red: fix once. Still red: revert every commit of yours since the claim, newest first, in one push; list the commits, never a range (add a `Fixes-red:` trailer if a red-`main` alert is open) and set the row `reverted` with the reason. Count failed tries on the row; at the third set it `blocked (<reason>)` for the owner. Never touch other commits, never skip or weaken a test.
8. Report task, commit or pull request, verdict, what was not checked, open questions, at most three lesson lines. End the session.

A finished session is not a finished task. The session may end with a pending verdict; the row stays open until CI of the commit is green. The project's close job marks it then; without such a job, the session that collects the verdict does. A commit that was reverted or marked `Partial:`, or a row that was paused, is not closed by a green CI. A green CI with nothing to run does not meet an acceptance that names a test.

## Ask, do not do
A step that cannot be undone or destroys data, gives more access or removes a protection, leaves the project (publish, send, pay, production), or would be a guess: set the row `blocked (<reason>)` and ask once, with the action, the target, the options, your recommendation and how to undo it. A yes covers only what was named. A refusal by a hook or permission rule is reported, never reached another way.

## Stop when
- the row is closed with a green verdict on the pushed commit;
- the verdict is still pending at the time limit: end with a note saying how to collect it;
- the task needs an owner decision: set the row `blocked (<reason>)` and add an owner row (only a design question with a documented default goes on, as data marked "proposed"; never money, publishing or anything irreversible);
- the session budget says to hand off, in this order: push the passing slice with a `Partial: <ID>` line (green CI then keeps the row open), write and push the task's handoff file, pause the row with what remains, end. The pause is last because it frees the row. Past the block limit of the session budget, write the handoff file first, then run the gate and push: the gate refuses a push without it.

## Dispatch
One code task in progress per repository unless rows touch separate paths. A brief carries: task ID, the row, documents to read, the acceptance command, model class, one to three skills. Nothing ready or CI queued: stop and say so; do not invent work.

## Writing a row
Read `references/task-row.md`.

## Task done when
The task's acceptance passes by test or command, the CI verdict on the pushed commit is green, and the row says `done (<commit>)`.
