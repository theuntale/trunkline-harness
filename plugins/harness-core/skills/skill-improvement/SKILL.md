---
name: skill-improvement
description: "Decide whether repeated work deserves a skill, then audit, trim, merge or archive skills with evidence and a before and after check, and find contradictions between skills and rules. Use to create, adopt or review skills, or after a skill was marked as wrong. Not for one lesson (session-retro)."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/trunkline-harness"
---

# Collect and improve skills

Work in the source repository of the skills, never in synced copies. One skill or one tight family per change.

| You have | Do |
|---|---|
| repeated work or corrections, "make a skill for X" | step 1, then 2 to 5 |
| a skill from elsewhere, or overlapping or heavy skills | `references/collecting.md` |
| skills or rules that may contradict each other | `references/contradictions.md` |
| one weak skill | steps 2 to 5 |

## 1. Does it deserve a skill?
All four must hold, otherwise give it a cheaper place or drop it and say why:
1. It came up in three separate tasks, or one failure reproduces at will.
2. It needs judgement. What a test, hook or script can do is not a skill; what every session needs is one instruction line.
3. Nothing covers it already, including archived skills and open backlog rows. A near match gets a section, not a neighbour.
4. The model gets it wrong without the skill. Text a model wrote from its own knowledge rarely adds anything; the owner's steps, limits and real mistakes do.

## 2. Find the gap before editing
One of: a problem mark (an automatic one counts only if the user's words confirm it), a failed or redone task, a failure on two or three realistic tasks run with the current text (or with none), or a measurable defect: over budget, wrong trigger, duplicate, contradiction, stale command. No evidence, no edit.
First read `references/rejected-edits.md`; for a real failure add its case and see it fail (`references/case-from-failure.md`).

## 3. Edit within budgets
- `SKILL.md` about 5 KB at most; detail in `references/`, one level deep, each linked with "read when X".
- Description at most 500 characters: what it does, "Use when", "Not for". Do not copy test prompts into it.
- Add only what the model does not know: commands, paths, limits, conditions. One default and one fallback beat a menu.
- A "gotcha" line only for a mistake that happened. One kind of change at a time.

## 4. Check before and after
Write tasks and pass criteria before editing, and keep one or two you do not look at while tuning. Fresh context per run, at least two runs each of old text, new text and no skill. Grade by script, else by a fresh agent that does not know which is which, never by the author. Include one prompt that must not trigger the skill.
- Old is as good: keep old.
- `helped` or `hurt` needs a difference of at least two answers; less is `no effect`.
- No skill is as good: the tasks are too easy, take harder ones. Still equal: trim or archive.
- Cannot run it: write "not measured".

## 5. Ship
Commit with the gap, size before and after, and the result: `helped`, `hurt`, `no effect` or `not measured`. `helped` only with a measured comparison. A dropped edit goes to `references/rejected-edits.md`.

## Done when
The change has named evidence, the gate passes, and the result word is recorded.

## Stop when
Step 1 or 2 gives nothing, or the disputed point belongs to the owner. Offer at most three new skills at a time.
