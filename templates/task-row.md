# Task templates

## Row in `docs/backlog.md`

```
| ID | Task | Depends | Priority | Tag | Status | Acceptance |
|---|---|---|---|---|---|---|
| PX-12 | Add retry to the export client | PX-10..PX-11, other-repo#CF-1 | P2 | auto | todo | Test: tests/test_export.py::test_retry / `make check` / `tasks/PX-12.md` |
```

## `docs/tasks/PX-12.md`

```
## Task
One paragraph: what and why. Skills to load: dev-factory, <domain skill>.
## Acceptance criteria
- a test or a command that proves each point
## Notes
Docs to read (paths only). Known traps. Out of scope.
```

## Handoff file

`handoffs/<ID>.md`, one per task. Commit and push it: the next session reads it from its own checkout.

```
# Handoff: <topic>
Written: <date, time, timezone>. Verify before acting.
## Goal
## State       done / in progress / not started; branch, commit, job ids, files
## Decisions   what was decided and what was rejected, with the reason
## Dead ends   what failed and why
## Next steps  1. exact command or file
## Open questions   for the owner, with a recommended answer
```

## Final report of a task

`task ID, sha or PR, CI verdict, <token line>, open questions, at most three lesson lines` and nothing else.

## `.claude/skills.txt`

```
standard: v1
check: <your check command>
backlog: docs/backlog.md
archive: docs/backlog-archive.md
backlog-format: v1
wip: 1
cap: 4
dispatch: off
# ci-standard: v1   (enable once the workflow checker reports no FAIL)
model: sonnet
engineering-standard
dev-factory
handoff
```

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
