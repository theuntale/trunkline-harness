# Task row contract

Read when writing or reviewing backlog rows.

| Field | Rule |
|---|---|
| ID | stable, never reused (`AB-12`) |
| Task | verb and object in the owner's words; name the file or command surface |
| Depends | only real ordering; independent rows stay parallel |
| Tag | `auto`; `design` when the answer is a decision; `needs-owner` for owner-only work |
| Status | `todo`, `in-progress (<session>)`, `done (<commit>)`, `blocked (<reason>)`, `reverted (<commit>): <reason>` |
| Acceptance | a test named `file::name`, a command with its expected output, or a named verdict. "Works well", "documented" and "reviewed" have no checker and are not acceptance |

A row fits one session and has at most one reason to fail. Owner-only steps are their own rows, never buried in an `auto` row. A documentation row says `docs-only` and names the check that guards the document. A claim older than its time limit (for example 6 hours) is stale and can be released, with a note why, but only if nothing was delivered (no commit on the default branch since the claim, no open pull request).

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
