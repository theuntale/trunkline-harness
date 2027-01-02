# Case from a failure

Read when the evidence is a real failure: a problem mark, a failed check, a redo, the user's correction.

1. Before touching the skill, write one case: a realistic prompt and what the answer must and must not do. Name the source (commit, mark, alert) and the kind of failure in a few words: `skipped check`, `stale command`, `wrong trigger`, `missing step`, `ignored limit`, `wrong default`.
2. Put the case in another situation than the failure's own. It checks the behaviour, not one ready-made answer, and its prompt does not go into the skill.
3. Run it with the current text and see it fail. If it passes, the skill is not the cause: do not edit it. No way to run it: write `not seen failing` in the change note.
4. Edit, then run it again.

Proof of a failure is the user's words or a failed check, never the agent's own account.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
