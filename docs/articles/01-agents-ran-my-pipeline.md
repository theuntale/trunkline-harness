# I let AI agents run my dev pipeline for three weeks. Here is what the numbers say.

AI coding agents write code well enough. The harder question is what stops them from breaking things. This article is about that: the checks, the task queue and the cost tracking that sit around the agents.

For about three weeks I ran five code repositories (a strategy game, a video-editing tool, a multiplayer game server, a YouTube channel repo and the harness itself). Claude Code agents made most of the commits. What kept it from turning into a mess was a handful of boring rules that a computer enforces, instead of rules written in a document that nobody has to follow. This repository describes that setup in plain documents, with no code, so you can read it before you trust it.

**A few words first.**
- *Harness*: everything around the agent that is not the agent itself: checks, rules, queue, cost tracking.
- *CI*: an automatic test run that starts when code is pushed. "Green" means it passed, "red" means it failed.
- *Main (trunk)*: the one shared version of the code that everything ends up in.
- *Pull request*: a proposed change that waits to be added to main.
- *Revert*: undoing a change that turned out to be bad.
- *Token*: the unit in which AI usage is counted and billed.

**Period and sources.** All numbers cover 5 to 23 December 2026 unless a line says otherwise. Git and GitHub numbers cover the whole period. CI numbers cover it too, counted per commit, except the pull-request run figure, which is a sample of the last days (see section 1). Token numbers cover only the cloud sessions of one coordinating project, not my own PC sessions, so total spend is understated. I mark each number as measured or estimated, and I list what I could not measure.

| What | Number | Kind |
|---|---|---|
| Commits to main, five repos | 2,094 | measured |
| Merged pull requests | 629 | measured |
| Agent sessions | up to about 1,100 (a session that touched two repos counts twice) | upper bound |
| Reverts | 0 | measured |

## 1. Written rules get ignored. Automatic checks do not.

My first rulebook was a long instructions file. Agents followed it about as well as people follow a company wiki. The fix was to turn each rule into a check that can fail. One `check` command runs the style checker, the tests, a rule that test coverage may only go up, and a few more tests. A hook (a small automatic step) refuses to push code unless that command printed `OK`. A rule that no tool can check stays as text, and is listed as such.

- 1,042 of 1,205 decided commits on main were green at first try (86.5%), 5 to 23 December, five repositories. A further 377 commits are undecided (a check was cancelled, mostly by a newer push) and are not counted. An earlier version of this article said "490 of 505 pushes (97%)": that was counted per run, not per commit, on a sample of the last 1 to 8 days.
- 971 of 1,008 pull-request runs passed (96%). 25 of the 37 failures came from one repository.
- The rule list has 42 rows. 30 are enforced automatically by code, hooks, CI or tests. 10 exist only as text, with a written reason why no tool can check them. 2 are still to do.
- Not measured: how often the check failed before a push. I did not log those attempts, so I cannot show a before and after for the check itself. The lesson: log the thing you are about to tune.

## 2. One task, one thread, one trunk

Agents are cheap. Merge conflicts, where two people or agents change the same code differently, are not. So the setup is:
- One task list row per task.
- A claim command, so two agents cannot take the same row.
- There are no long-lived side branches. A change reaches main by a direct push or by a short-lived pull request that merges itself; in the period measured here most changes went the pull request way, risky or not.
- No waiting for CI inside a session. An agent pushes, checks CI once, writes a short report and ends.

Results:
- 605 of 629 pull requests (96%) were merged automatically once checks were green. 168 (27%) carried a `risk` label. That label is only a marker; those pull requests also merge on green.
- The median time from opening to merge was between 3 and 26 minutes, depending on the repository. For the slowest tenth (the 90th percentile) it was 38 to 570 minutes. Those are pull requests that waited for a test machine or for me.
- 334 of 2,094 commits (16%) were fixes. There were no reverts.
- From 5 to 23 December main went red 63 times across five repositories (counted per check workflow), with a median of 40.2 minutes to green and a longest episode of 5,141.9 minutes. An earlier version of this article reported 8 incidents with medians of 55 to 517 minutes: that was a sample of the last 1 to 8 days. This is the number I like least. It is the reason I added an automatic revert of a breaking change on main.

## 3. Track AI usage like a cloud bill

Usage was the real cost, and nobody was watching it. Every session is logged: model, tokens, cache hits and tool calls. The final report of each task ends with one cost line.

- Sampled spend: about $335 to $355 at public API prices, across 217 sessions (6 to 22 December). The two figures differ because 12 sessions have two snapshots, and I did not remove the duplicates.
- Share of spend by model: Sonnet (mid-size) 84%, Opus (largest) 16%, Haiku (smallest) under 0.1%.
- The largest model took 73% of spend from 6 to 11 December and 0% from 12 to 22 December. What changed: I made the mid-size model the default, and allowed the largest one only for design work or after two failed tries. The first week has little data, so treat the 73% as rough.
- Cost per merged pull request in the skills repository fell from about $2.81 (6 to 11 December) to $1.84 (12 to 18) to $0.79 (19 to 22, partial). This is an estimate: spend covers the sampled sessions of one project, while pull requests cover the whole repository. Across all five repositories the figure is between roughly $0.5 and $1.7 per merged pull request. Because the token data covers only one project's cloud sessions, treat all these cost figures as lower bounds. Each figure is sampled spend in a period divided by pull requests merged in that period.
- Other habits that came out of the logs: hand a long session over to a fresh one at about 100 model calls, and use plain scripts, not the AI, for style checks, search and code generation.

![Left: cost per merged pull request in the skills repository fell from about 2.81 dollars (6 to 11 December) to 1.84 (12 to 18) to 0.79 (19 to 22, partial week). Estimate, lower bound. Right: 24 of every 100 agent commits needed a real follow-up fix within two days (278 of 1,154). A first version said 62 percent, which was a measuring error.](img/07-two-numbers.svg)

## 4. The number that matters is rework

Commits, lines and tasks per day tell you little about agents. The number to watch is rework: a change that needs a follow-up fix or a revert soon after.

My first version of the tool said 62% within 48 hours. It was wrong, in a useful way. It counted any later fix that touched the same file, including copied boilerplate and task-list edits. I excluded copies and bookkeeping files, and required the fix to share a task id or the very same lines as the original change. The result was **24%: 278 of 1,154 agent-made commits**, across five repositories, 5 to 23 December. Per repository: 30%, 22%, 7%, 36% and 7%.

That is high. Roughly one agent commit in four needed a real follow-up fix within two days. It showed me vague task descriptions, bad prompts and unreliable tests better than any review did. The line numbers used to match a fix to its original commit are approximate. This is not the industry measure called "deployment rework rate" or "change fail rate", so do not compare them.

## 5. Do not let strangers run code on your own machines

My test machines are my own PCs. That is fine for private repositories and a bad idea for a public one, because a pull request from a stranger can run code on your hardware. The [security model](../10-security-model.md) says where the line is. This repository has no automated workflows and no scripts at all.

## What did not work

- The first rework number (62%) was a measuring error, not a result.
- Several parts were added and later removed everywhere: an automated review step, automatic dependency-update pull requests, and matrix CI jobs (many test runs in parallel).
- Sessions that stay open to watch CI. A session that keeps checking burns tokens doing nothing. Now it pushes, checks once, reports and ends.
- No logging of check attempts (see section 1).

## What is in this repository

Documents and process skills as text (plus a few animated SVG pictures, no scripts): the workflow, the check and hooks, the task queue, the CI standard, usage accounting, the skills system, a security model and metric definitions, plus templates. There is nothing to run. Give the documents to your own coding agent, let it write the scripts for your stack, and read them before you run them. A short path to try this on an existing repository is in the [README](../../README.md#try-it-on-an-existing-repository).

## Takeaways

1. Turn every rule into a check that fails.
2. Work on one shared main, claim tasks, keep sessions short.
3. Track cost and rework per task before you tune anything.
4. Keep agents away from your own machines on public repositories.

If you run agents on real repositories and want to compare numbers, open an issue here. This is a personal project; replies are best effort.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
