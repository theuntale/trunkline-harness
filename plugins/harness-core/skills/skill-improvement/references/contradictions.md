# Finding contradictions between skills and rules

Read when asked to check skills or rules for contradictions, or before merging skills that cover one topic.

## What counts
Two texts that would make an agent act differently in the same situation:
- different numbers, limits, order of steps or thresholds;
- allowed in one place and forbidden in the other;
- two owners of one decision or topic;
- a skill that states a fact the code, config or decision records no longer match.

Not a contradiction: different wording, a rule next to its short version, an exception that says it is one.

## Run
1. Scope: every `SKILL.md` and reference file in question, shared instruction blocks, rule documents, and each project's instruction and agent files. Changelogs and history files are out.
2. Split by theme (for example git and CI, agents and models, code and tests, design, publishing), one read-only subagent per theme. Ask each for: file, line and exact quote of both sides, one line of consequence, which side looks current and why, and what it did not read. Without subagents, go theme by theme in separate passes.
3. Read both places of every pair yourself before it goes anywhere: subagents over-report and quote from memory. Then compare across themes for the same topic: limits, confirmations, who may publish or release, review rules, model choice.
4. Decide which side is current by evidence: a dated owner decision, then the code or config that enforces it, then the newer text. A bulk commit date is not evidence.

## Sort and report
| Case | Action |
|---|---|
| a later owner decision or the code settles it | list as "will be aligned", fix in one change per owning skill |
| permissions, publishing, money, taste, or no evidence which side is right | ask the owner; change nothing before the answer |
| not reproduced in the text | drop it |

The owner's list is in plain words, without file names: what one says, what the other says, what goes wrong, what you recommend. Ask the few big ones as separate choices and group the small ones into one numbered list. File and line evidence goes to a findings file beside it.

When a rule permits or forbids something and the sides are equally current, the stricter one holds until the owner answers.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
