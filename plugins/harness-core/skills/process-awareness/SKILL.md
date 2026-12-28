---
name: process-awareness
description: "Stop and check your own explanation before going on: facts with proof, what would disprove your version, who depends on the change, three ways it breaks, then go on, change, revert or ask. Use after the same failure repeats, when two facts contradict, or before a risky or hard-to-undo step. Not for finding a bug's cause (systematic-debugging)."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/trunkline-harness"
---

# Process awareness

A loop feels like progress because each try differs a little. Pause in writing, briefly.

## When
- The same failure three times, or six failing results in a row.
- Two facts you hold contradict each other (passes locally, fails in CI).
- The next step touches CI, hooks, a stored format or shared files, or cannot be undone.
- You are about to repeat a failed step with a small variation.

Not for the first failure of something new: read the error and fix it.

## 1. Facts with proof
List what you know, each with the proof seen in this session: command and output line, file and line, commit. Everything else is a guess. More guesses than facts: go and look before the next change.

## 2. What would disprove my version
State your explanation in one sentence. Name one observation that would show it wrong, and run the command that would show it. "Nothing could" means it is not testable yet: narrow it.

## 3. Who depends on the change
Name who reads, runs or receives what you are changing. Search for callers; do not remember them.

## 4. Three ways it breaks
Three ways the plan could fail and the first sign of each. Check the likeliest now.

## 5. Decide, with a stop condition
One of:
- **Go on:** facts support the version. State "if X is still failing after this step, I change approach".
- **Change:** disproved or untested. A new approach, not a variation.
- **Revert:** you made it worse or cannot say what you did. Return to the last passing state without discarding others' work, then start from the facts.
- **Ask:** an owner choice, or missing access. One question, your recommendation, what you do meanwhile.

The stop condition is a number or an observable event, never "if it does not work". After a pause you get one more try; then change, revert or ask.

## Never
Retry to see whether it passes now, weaken a check to turn it green, or widen the change to "everything nearby".

## Done when
The reply or scratch file holds the facts, the disproof check and its result, and one decision with its stop condition. The decision is the next action.

## Stop when
The stop condition fires.
