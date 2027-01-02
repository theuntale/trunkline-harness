---
name: session-retro
description: "Turn one real lesson from a session into a small durable fix in the one place that owns it: a test, a rule line, a skill, a decision record. Use after a failure, rework, a wrong or missing skill, a repeated manual step, or when asked for a retro. Not for finding a bug's cause (systematic-debugging)."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/trunkline-harness"
---

# Session retro

A lesson ends as a small committed change, not as chat text.

## 1. Is there a lesson?
Say "no lesson" and stop unless at least one is true:
- a check or CI step failed for a reason a rule could have prevented;
- work was redone because an instruction was missing, stale or wrong;
- a skill misled you, or none fit;
- the same manual sequence ran twice;
- the session cost far more than the task needed.

A one-off that cost nothing is not saved. One exception: the user corrected you after a skill was loaded. Record the correction against that skill even once, with their words as the proof; it is a lead for skill-improvement, not yet a reason to edit.

## 2. The same obstacle twice
The first time you may work around a failure, limit or broken check, and you name it in the report. The second time, look for its cause at once and fix it, or hand the cause to a separate task. Do not work around it again.

## 3. Route it to its owner
| Lesson | Goes to |
|---|---|
| a check a script could do | a test, lint rule or gate step (preferred) |
| a rule most sessions need | one line in the project's instruction file |
| detail only some tasks need | a lessons file linked from the document those tasks read |
| a skill was wrong, vague or never triggered | that skill, in its source repository, never a synced copy |
| a recurring task with no skill | propose one (see skill-improvement) |
| a decision | a decision record in the project's decision register |

## 4. Write it small
- One line, as a rule with its action: `<date> <title>. Do instead: <action>`. No action, no entry.
- Add when it applies and the evidence: a commit, a failing command, a log line. "The fix got merged" is not evidence that the lesson changes an outcome. No evidence: drop it.
- Replace the stale text it corrects. Keep a lessons file to about ten entries per topic.
- An always-loaded instruction file is paid for on every turn: to add a line, shorten another.
- Changes to the gate, hooks or sync become a backlog row, not an edit in passing. Money and publishing rules need the owner's yes.

## Done when
Each lesson is reported in one line, "what failed, where the fix landed (file or commit)", and the diff was shown.

## Stop when
No lesson passes step 1, or every lesson that does is placed. Do not collect more than three.
