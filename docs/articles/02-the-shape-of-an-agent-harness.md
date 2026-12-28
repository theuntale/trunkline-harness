# What an agent harness is, in plain words

AI coding agents are fast and forgetful. They follow your rules for a while, then the conversation gets long and they quietly stop. A harness is what you build around them so that this does not matter.

This is the first of four short plain-language articles (the [numbers](01-agents-ran-my-pipeline.md) are in a separate one). This one is the map. The second follows one change from start to finish. The third is about cost and repeated mistakes. The fourth is about who should do this at all, and who should not.

**Three words first.**
- *Harness*: everything around the agent that is not the agent: checks, rules, a task list, limits, numbers.
- *Main*: the one shared version of the code, where finished work ends up.
- *CI*: an automatic test run that starts when code is pushed. Green means it passed. Red means it failed.

## Think of a restaurant kitchen

Imagine a kitchen where the cooks are very fast, but each one forgets everything after every dish. You would not fix that by giving them a longer speech about quality. You would build the kitchen so that mistakes are hard to make and easy to catch.

That is the whole idea. Each part of a harness has a kitchen twin.

| In the kitchen | In the harness | What it is for |
|---|---|---|
| An order ticket on the rail | a **task** in the backlog | one place that says what is next |
| A cook takes the ticket | the **claim**: a mark that a task is taken | two cooks never make the same dish |
| The dish is tasted at the pass before it leaves | the **gate**: one command that says `OK` or shows what failed | bad work does not leave the kitchen |
| The dining room | **main**: the shared version of the code | where finished work is served |
| A second check at the table, and a dish taken back | **CI** (the machine check) and **revert** (undoing a change) | catches what the first check missed, and removes it fast |
| Recipe cards | **skills**: short notes the agent reads when a task matches | know-how written once, used by every cook |
| The food bill | **token cost**: what the AI usage costs | tells you what each dish really cost |
| A shift limit | the **session budget**: a warning, then a stop | a lost cook cannot work all night on your money |
| The owner sets the menu | **you** | decide what to cook, answer what no tool can |

The comparison is not perfect. A real cook remembers yesterday and an agent does not, and a kitchen has no machine that writes the recipe cards. Where it stops helping, the articles say the plain thing.

![Eight tiles. Top row: the owner sets the menu, tickets wait on the backlog rail, one cook takes one ticket, the dish is tasted at the gate. Bottom row: the dining room is main, CI checks again at the table, recipe cards are skills, the shift limit and food bill are the budget.](img/02-kitchen-map.svg)

## The one rule behind it

**If a rule matters, let a machine enforce it.** A rule that only lives in an instructions file gets forgotten, just like a rule on a poster in the kitchen. So a rule becomes a check that can fail, a hook that can say no, or a test. A few rules cannot be checked by any tool. Those stay as text, but they are listed, with the reason, so you can see which ones depend on good will. Some of them are serious: in [our table](../14-delegation.md#the-table), deploying, deleting data, publishing, money and keys are still held by text.

A second idea follows. **Let plain scripts do the boring work, and let the model read only a short answer.** Counting lines, searching, formatting: scripts. The model gets `OK`, or the last few lines of what broke. That keeps its working memory small and its attention on judgment.

## What you still decide

You choose goals and order. You answer the questions that only a person should answer: money, publishing, anything that cannot be undone. And you read one short summary a day. The agents write code, fix tests, tidy up, and undo their own mistakes. You are watching the kitchen, not tasting every plate.

## What it does not do

It does not make the agents right. It makes wrong code cheap to notice and cheap to undo. It is also not a lock-up: the agent runs with your permissions, so for code you do not trust, use real isolation.

## Where the details are

Every rule and format is in the [documentation of this repository](../01-overview.md). It is documents only, with no code to run. You give the documents to your own coding agent, it writes the scripts for your setup, and you read them before anything runs.

Next: [what happens to one change, step by step](03-life-of-one-change.md).

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
