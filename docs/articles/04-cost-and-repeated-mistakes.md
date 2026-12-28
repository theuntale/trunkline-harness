# Keeping cost and repeated mistakes under control

Two things grow quietly when agents do most of the work: the bill, and the number of times the same mistake is made. A harness has three small tools for this: a session limit, a shared set of notes (skills) and a few numbers.

**Three words first.**
- *Token*: the unit in which AI usage is counted and billed.
- *Context*: everything the model has in front of it on each step. It is read again on every step, so a long session keeps paying for old material.
- *Skill*: a short note, in a file, that an agent reads only when a task matches it.

## Where the money goes

The author measured their own sessions. Most of the cost was not the work itself. It was the long sessions that kept re-reading their own history, and the fixed set of instructions loaded at the start of every session. Output from commands was a small part. So the savings come from short sessions, a small fixed start-up, and a cheaper model for ordinary work. Measure yours: your split may differ.

## The session limit (the shift limit)

An agent that loses its way can run for hours. So the harness counts steps. One step is one reply from the model.

| When | What happens |
|---|---|
| At 60 steps | a reminder: finish the current step, start nothing new |
| At 100 steps | "hand over now" |
| At 200 steps | most tools are switched off, only saving work is allowed (where the hook loads) |

![A bar from 0 to 200 calls. At 60 calls the session gets a reminder to finish the step. At 100 it is told to hand off now. At 200 every tool except git and the notes file is locked.](img/05-shift-limit.svg)

The same limits apply to the size of the context: a reminder at 200k tokens, "hand over now" at 266k.

Handing over means writing a short note: the goal, what is done, what was tried and failed, and exactly what to do next. A fresh session starts from that note and not from the long chat history. One task per session, and a new session for the next one.

Ordinary work goes to a mid-priced model. Simple searching goes to the cheapest. Only design work, or a bug that two cheap tries could not fix, goes to a strong one. The strong model is meant to take a minority of the spending. The cheap and default models are set in the project's settings; choosing the strong one is a written rule the agent follows.

## Skills: write know-how once (recipe cards)

If you explain the same thing to an agent in every project, put it in a skill. A skill is a few pages that the agent loads only when the task needs it. The always-loaded instructions stay short.

One central place keeps the originals. Each project gets copies and never edits them. If a skill is wrong, you fix it in the central place and the fix is copied out to every project. A skill that nobody uses for two months is a candidate for the archive, not for polishing. The owner is asked first, and the file is moved, not deleted. A change to a skill needs a reason you can show: a failed task or a mistake that keeps coming back.

*Without it:* the same lesson is learned again and again, by every agent, in every project, and paid for each time.

## Repeated mistakes

A small log notes which skills were used and which failures keep happening, never what you typed or what the code says. A failure that shows up in three separate sessions deserves a new rule, a test or a line in a skill.

There is also a "you seem stuck" warning for an agent that keeps failing in the same way. A model read 61 of its warnings and judged them: of the 57 it could decide, fewer than half were real (47 percent). No person checked them, and they came from the same logs the counting was tuned on. So it stays a warning that never stops anything. The bar for making it stop work is written down: at least 90 percent right, over at least 30 checked cases.

## A few numbers, with their meaning

The harness tracks a short list: cost per task, how often an agent's work has to be redone, how often CI turns red after a push, and how long things wait in line. Three rules for using them:

- Change a rule only for a measured reason, and check afterwards.
- Never turn a number into a target. It stops being a measurement.
- Say what you measured. An early "redo rate" of 62 percent turned out to be a counting mistake, and the docs say so.

## What is still open

Automatic undo has no result numbers yet. The "stuck" warning is too often wrong to block anything. The details are in the [full docs](../06-token-economy.md).

Next: [who should do this, and who should not](05-who-it-is-for.md).

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
