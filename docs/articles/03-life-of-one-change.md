# One change, start to finish

Think of one order ticket going through the kitchen from [the map article](02-the-shape-of-an-agent-harness.md): a cook takes it, tastes the dish at the pass, and it goes out to the dining room. A harness is easiest to understand as a route. Here is one ordinary task going down it, and what would go wrong at each step if the step did not exist.

**The task:** *"Add a dark-mode switch to the settings page."*

**Four words first.**
- *Gate*: one command that prints `OK`, or shows the last lines of what failed.
- *Main*: the shared version of the code.
- *CI*: the automatic test run on the server. Green means passed, red means failed.
- *Revert*: a new change that undoes an earlier one.

![A flat drawing of a restaurant kitchen in three steps. 1, claim: two cooks reach for the same order ticket from the backlog rack; the first takes it, the second sees it is taken. 2, gate: the first cook prepares the dish and carries it toward the pass. The dish has a flaw, a red barrier stops it and a red cross lights up; the cook goes back, fixes it, comes again, the light turns green and the barrier opens. 3, main: the checked dish with a green tick is set on a table in the dining room.](img/01-task-journey.svg)

## 1. Claim the task

The agent first marks the task as taken, by saving a small note to main. If a second agent tries to take the same task a moment later, it is told the task is taken and stops.

*Without it:* two agents build the same switch in two different ways, and one of them has wasted its time and your money.

## 2. Read only what the task names

The agent opens the task, the page it points to, and nothing else. Not the whole project.

*Without it:* the agent fills its memory with things it does not need, gets slower and more expensive, and starts to forget the actual job.

## 3. Write the test first

The agent writes a test that fails now (the switch does not exist yet), then writes the smallest change that makes it pass. If it sees something else broken on the way, it writes that down as a new task and does not fix it.

*Without it:* nobody knows what "done" means. The change grows, and a passing result proves nothing.

## 4. Check at the pass, then push

The agent saves its work, then runs the gate. If anything is wrong, the gate shows the lines that look like errors and the end of the log, and the agent fixes it. If everything is fine, the gate prints `OK` and records that this exact version passed.

When the agent then tries to push, a guard looks for that record. No record, no push.

*Without it:* a half-finished or broken change reaches main, and everyone after it works on top of the damage.

The order is important: save, then check, then push. If the agent edits anything after the check, the record no longer fits and it has to check again. A famous beginner's mistake is to chain the check and the push with a character that pushes even when the check failed. The guard has to be tested for that.

The guard must also "fail closed". If the tool that runs it is missing from the machine, the guard has to refuse the push, not quietly allow it. A guard that disappears when something breaks is worse than no guard.

![Two lanes. Top lane: a dish is made, tasted and stamped, the guard at the door finds a stamp that matches this dish and lets it through. Bottom lane: the dish is changed after the stamp was made, the stamp no longer matches, the guard sends it back.](img/04-stamp-and-guard.svg)

## 5. Ask once, then leave

After the push the agent asks the server one question: did the tests pass? Then it writes a short report and ends. It does not sit and watch.

*Without it:* the agent waits for minutes or hours, paying for every moment of waiting, while a plain machine could have done the waiting for free.

## 6. When it goes wrong (the dish comes back)

| What CI says | What happens |
|---|---|
| Green | The task is marked done by an automatic step, with no model involved. |
| Red, and it is the agent's change | The agent gets one try to fix it. If that fails too, it undoes its own change. |
| Not known yet | The agent leaves a one-line note for whoever checks later. |

If main turns red, one alert is opened for you. While it is open, new pushes are refused unless they are about fixing it. When main is green again, the alert closes itself.

There is also an optional step: **automatic undo**. If a merged change makes main red, the system first runs the failed tests once more. Sometimes a test just fails by chance, and in that case nothing is undone and a note says so. If the second run is red too, the system prepares an undo for that one change. It is optional, it starts in a mode that only says what it *would* do, and its real effect has not been measured yet.

*Without it:* main stays red overnight, and every agent that starts in the morning begins on a broken base.

![Kitchen scene in two cases. Case 1: the dish reaches the table in the dining room, a magnifier checks it, a green tick lights up, the guest is happy and the ticket on the backlog rail is marked done. Case 2: after one fix the check is still red, a red cross lights up, the dish is carried back to the kitchen and the ticket is marked reverted.](img/03-served-and-taken-back.svg)

## 7. Many changes at once

When many agents finish at the same moment, changes that were fine on their own can break each other. So where a project turns on the landing queue (it is optional and covers pull requests only), the system lets one change through at a time, and each one must be tested on top of the latest main first. This is best effort: someone who saves to main directly can slip in between, and the server check on main is what catches that. A small change also does not jump ahead of a big one whose tests started earlier, or the big one could wait for hours.

## What the human did

Nothing during the route. You would have seen one line in the morning summary: the task, whether it went green, and the cost.

Next: [what keeps the cost and the repeated mistakes under control](04-cost-and-repeated-mistakes.md).

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
