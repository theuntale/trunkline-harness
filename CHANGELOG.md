# Changelog

## Unreleased

Proposed as 1.1.0.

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
