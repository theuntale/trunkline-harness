# Backlog format BF-v1

One backlog format and place for every Trunkline repo, so `factory`, the dispatcher, the intake bridge and the harness dashboard read all projects the same way. Checked by `factory format` (run by `factory lint` and so by the gate) in every repo whose `.claude/skills.txt` has `backlog-format: v1`.

## Place
```
.claude/skills.txt:   backlog: docs/backlog.md
                      archive: docs/backlog-archive.md
                      backlog-format: v1
docs/backlog.md           active rows, queue order = row order
docs/backlog-archive.md   done rows (an ID lives in one file)
docs/tasks/<ID>.md        optional details; sections `## Task`, `## Acceptance criteria`, `## Notes`
```
Exactly these paths and one line each. Dashboard and factory find the backlog only through those lines. Phase or topic grouping = `##` headings inside `docs/backlog.md` (several tables allowed, same header). Free text (rules, owner decisions) goes above the first table or into `docs/backlog-guide.md`.

## Row
```
| ID | Task | Depends | Priority | Tag | Status | Acceptance |
|---|---|---|---|---|---|---|
| PX-22 | Render manifest ... | other-repo#PX-1, PX-20..PX-21 | P2 | auto | todo | Test: ... / `command` / `tasks/PX-22.md` |
```
- Columns are found by header name. Required: `ID`, `Task`, `Depends`, `Tag`, `Status`. `Priority` and `Acceptance` (or `Details`) are recommended; other columns are allowed. A table without them is valid: an `auto` row then names its task file, for example in the `Task` cell, and the acceptance lives there.
- **ID**: `PREFIX-N` (`PX-20`, series `SEC-2`, intake `PX-I12`, phase style `T1.3`). Never renumbered or reused; task commits carry it as the Conventional Commit scope.
- **Depends**: `—`/empty, local IDs, ranges `PX-20..PX-23`, other repos `repo#ID`.
- **Priority**: empty (= P5) or `P0`..`P9`; `next` takes the lowest, then queue order.
- **Tag**: `auto`, `auto+local`, `auto+local+gpu`, `mech`, `design`, `batch`, `needs-owner` (👤: only the owner decides or does it).
- **Status** starts with `todo`, `in-progress`, `blocked`, `done` or `reverted`; details go in brackets: `done (abc1234, CI green)`, `blocked (reason)`, `todo (slice 1 done: ...)`. Not done until the status starts with `done` or the ID is in the archive.
- **Acceptance** of every open `auto` row (its cell or its task file) names a test, a `command` or a PASS verdict (`factory lint`).
- Archive rows: any table with `ID` and `Task` columns (extra: commit, date).

## Not allowed
Checklist rows (`- [ ] **T1.1**`), several `backlog:` files or globs, another path, a Tag or Status outside the lists, a duplicate ID, an ID in both files.
`factory` still reads the legacy formats for projects without `backlog-format: v1`; migrating means moving rows, not renaming IDs.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
