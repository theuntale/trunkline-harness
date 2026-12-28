---
name: dev-factory
description: "Run backlog tasks unattended: claim one row, test first, pass the gate, push, take the CI verdict, close or revert. Use when asked to take or implement a backlog task by ID, dispatch the next task, write a task row or close a factory session. Not for planning or design work."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/trunkline-harness"
---

# Task factory

The owner sets goals and answers questions; agents do the tasks under checks that do not depend on the agent's opinion. One task, one session.

## What the project must have
A backlog table (ID, Task, Depends, Priority, Tag, Status, Acceptance), one check command that prints `OK` or a failing tail (the gate), and a CI verdict you can read per commit. If one is missing, say which and stop: do not simulate it. The commands below (`claim`, `verdict`) are whatever the project built for them.

## Who decides
| Owner | Factory |
|---|---|
| goals, order, daily cap | picking the next ready `auto` row |
| rows tagged `needs-owner`: money, publishing, licences, hardware, secrets, anything irreversible | code, tests, CI, refactoring, docs of what was built |
| releases | one fix forward, or a revert of its own commit |

## Work one task
1. Claim the row before any work. A claim is a pushed status change, so a second session sees it and gets refused. Refused, or a dependency not done: stop and report, change nothing.
2. Bring the branch up to date. Read the row and only the documents it names. Looks bigger than about two days: stop and propose a split.
3. Write the tests from the acceptance cell first and see them fail. Then the smallest change that passes. A risky change (stored format, protocol, permissions, CI) gets a test that pins the risk.
4. While fixing, run only the failing tests.
5. One commit, task ID in the scope. Bring it onto the latest default branch, then run the gate once: it must print `OK`. Push only as "gate passes, then push", never joined with `;`.
6. Read the CI verdict for your commit: green, red or pending. Ask with one blocking command that has a time limit; never poll in a loop.
7. Red: fix once. Still red: revert your own commit and set the row `reverted` with the reason. Never touch other commits, never skip or weaken a test.
8. Close: report task, commit, verdict, what was not checked, open questions. End the session.

## Stop when
- the row is closed with a green verdict on the pushed commit;
- the verdict is still pending at the time limit: end with a note saying how to collect it;
- the task needs an owner decision: apply the documented default as data marked "proposed" if there is one, else set the row `blocked (<reason>)` and add an owner row;
- the session budget warns: push the passing slice, note what remains, end.

## Dispatch
One code task in progress per repository unless rows touch separate paths. A brief carries: task ID, the row, documents to read, the acceptance command, model class, one to three skills. Nothing ready or CI queued: stop and say so; do not invent work.

## Writing a row
Read `references/task-row.md`.

## Done when
The row's acceptance passes by test or command, the CI verdict on the pushed commit is green, and the row says `done (<commit>)`.
