# 11 Metrics

Rules: deterministic, no model, no personal data. Counts, ratios and durations only.

## Core numbers

| Metric | Definition |
|---|---|
| Tokens and cost per task | `line` at close; list-price equivalent, not a bill |
| Cost per accepted task (ours counts only the token cost of sessions that landed a commit for the task; the rest is a recommendation) | all spend on a task, including failed, abandoned and reverted tries and later rework fixes, summed and divided by the number of accepted tasks (done, CI green, not reverted within 48 h). Add CI minutes and owner interventions as separate columns |
| Strong-model share | share of spend on the strong tier; target under 20 % |
| Median startup context | everything loaded before the first prompt |
| Runaway sessions | local 120+ [model calls](06-token-economy.md#what-is-counted); cloud over a few dollars in one day |
| **Rework rate** | commits made by an agent (trailer with the agent name or session) that within 48 h are reverted (`This reverts commit`) or repaired: a `fix` commit changes or removes a line that `git blame` gives to that commit, or inserts between two such lines. A shared file or task ID alone does not count. A base commit is an agent commit that is not itself a fix or revert and touches at least one file of its own (synced copies, backlog, changelog, status, lock and version files, build output and documents other than skill text do not count). Per model, project and week; squash merges lose the model name, so compare by project and week too |
| **Code rework, graphics apart** | the same rate split into code and graphics or design, guessed from file paths and subject words. Code is the main number: redoing a picture until it looks right is a different process from repairing a defect. An optional `Caught-by: ci\|review\|owner\|self` trailer on a `fix` says who found it |
| CI red-after-push | agent commits whose own check runs finished red |
| Claim to green time | claim commit to green CI of the task commit |
| Queue time p90 | wait for a runner per workflow |
| Cancelled share | share of self-hosted minutes spent on cancelled runs |
| Hosted minutes | billable GitHub-hosted minutes against the free quota |
| Owner queue | `needs-owner` rows and issues, with age |
| Skill usage | activations, problem marks, unused 14/60 days |
| Repeating failure signatures | tool failures seen in 3+ sessions |

Our rework rate is not the industry "deployment rework rate" (unplanned releases caused by a production incident), and CI red-after-push is not the industry change-fail rate (service degraded after release). Do not quote one as the other. The nearest we lack is recovery time after a red `main` (first red `main` CI after a push to the next green), which tells whether auto-revert works. As a running metric it is proposed, not yet tracked; the recount [below](#what-moved-day-by-day) is a one-off.

## Digest

Daily for the owner: done tasks (sha, CI), reverts and blocked rows, owner queue, red or pending main, tokens and cost, strong-model sessions with titles, one proposed process change with its measured reason. Weekly standing issue: KPI table for 7 days with the savings indicators against the week before (spend, sessions, cost per session, strong-model share, share of sessions from $5, cache read and write per session, coordinator sessions, split by project), PRs stuck without `automerge` or `needs-owner`, risk audit.

## Dashboard

A small web page on a machine you own reads: the factory status JSON of each repo, token daily files, usage events, rework, CI history snapshots (daily, because the platform keeps limited history), runner list, KPI history, hosted minutes. Rule: a metric appears only if it can be computed from files and the CI API; no manual entry. Telemetry from sessions can be added through the platform's OpenTelemetry export to a local collector.

## Traces

A trace is the timeline of one piece of work: a tree of timed steps (spans), each with a name, a parent, a duration and a status. Metrics say how much; a trace says where the time went and which step failed.

**What we collect.** The claims about Claude Code are `Checked: 2026-12`, [monitoring](https://code.claude.com/docs/en/monitoring-usage).

- Claude Code's OpenTelemetry traces, a beta feature, switched on per machine: one trace per user prompt turn, with spans for model requests and tool calls. Prompt text, tool input and tool output are redacted unless you turn them on; we do not.
- Spans from our own long-running pipeline, a media tool: one per job, with its kind, state, requester and duration.

A collector on our own machine receives both, is set to remove the email and account id attributes, writes files and exports nothing further. The dashboard keeps spans for 30 days and shows recent traces (as a timeline or a graph) and the slowest span types with errors and refusals.

**How it connects to the metrics.** Weakly. Traces sit in the same local store as usage metrics, but are not joined to a task, commit or pull request: cost per task comes from token accounting, not from traces. Only the pipeline's job spans feed a view of jobs.

**Not covered.** Sessions on machines that are not set up, including our cloud sessions; steps of CI jobs that send nothing; alerts on traces; judging whether an answer was good. A trace is not an audit record.

## Using the numbers

Change a rule only with a measured reason (e.g. "fixed context grew to 45k, trim `CLAUDE.md`"); after the change, the savings ledger reports its effect. Two weeks of history are the minimum before drawing conclusions. Never set a metric as a target (it stops measuring), never read one number alone, never compare different projects with each other, and do not spend more on measuring than on improving.

## What moved, day by day

![Daily numbers with harness changes marked](articles/img/08-harness-daily.svg)

Five repositories, 28 November to 28 December 2026. The harness changed almost every day, so changes are grouped into five periods and each period is compared with the one before it. Treat the verdicts as provisional (the periods are shorter than the two weeks asked for in [Using the numbers](#using-the-numbers)). This is a before-and-after comparison, not proof: the volume of work grew about sixtyfold over the month, and the mix of repositories changed with it.

| Period and main changes | Main green at first try, % (green/decided; undecided commits) | Confirmed green, % of all commits | PR open to merge, median / p90, min (PRs) | Red main, repo-hours a day | Rework in 48 h, % (commits) | Verdict |
|---|---|---|---|---|---|---|
| Before the harness, 28 Nov to 4 Dec | 79.0 (384/486; 238) | 53.0 | 5.5 / 39.8 (11) | 6.6 | not comparable | baseline |
| A. 5-11 Dec: standard, gate hook, call budget, automerge | 80.5 (412/512; 109) | 66.3 | 3.6 / 30.6 (59) | 18.6 | 29.1 (412) | red main worse; CI no visible change |
| B. 12-17 Dec: never wait for CI, AI review removed | 92.7 (341/368; 79) | 76.3 | 13.9 / 221.8 (339) | 5.7 | 16.7 (294) | CI and red main better; p90 worse |
| C. 18-21 Dec: automerge waits for more checks | 89.6 (180/201; 119) | 56.3 | 7.6 / 41.5 (127) | 6.1 | 25.5 (243) | p90 better; rest no visible change |
| D. 22-24 Dec: checks moved into CI, new runner lanes | 90.9 (170/187; 93) | 60.7 | 61.9 / 496.7 (199) | 8.6 | 33.3 (396) | merge time worse; rest no visible change |
| E. 25-28 Dec: tested heads only, auto-revert, queue fixes | 97.6 (367/376; 79) | 80.7 | 11.4 / 259.3 (414) | 4.0 | 21.2 (273, two days) | CI and median merge time better; rework: not enough data |

How the numbers are counted:

- **Main green at first try:** counted per commit, not per run. A commit is green when attempt 1 of every check workflow on it succeeded; a rerun that passed does not count. It is red when any of them failed, timed out or did not start. If none failed but one was cancelled or has not finished, the commit is undecided and left out (the second number in the brackets). Red commits are always decided and green ones need every check to finish, so the percentage is on the cautious side.
- **Confirmed green, % of all commits:** the same green commits divided by decided plus undecided ones. It answers another question (how many commits have a green result of their own); an undecided commit is not a bad one, a later batch may have checked it.
- **PR open to merge:** merged pull requests, by merge day.
- **Red main:** from the first failed check on main to the next green run of the same workflow, earlier attempts of rerun runs included, overlaps within a repository counted once. Only check workflows are counted.
- **Rework:** an agent commit reverted, or repaired by a `fix` commit on the same task or the same lines, within 48 hours. This table was counted with this older, looser definition; do not compare it with numbers from the [definition above](#core-numbers), which gives lower ones. The last 48 hours are left out. Before the harness most commits had no `fix:` prefix, so that period cannot be compared.
- **Better or worse:** days are resampled within each period; a difference is called only when its 95 % interval does not include zero. With three to seven days per period this is a weak test.
- **Not shown: tokens and cost per accepted task.** Session costs were recorded for too few sessions on most days to give an honest daily number.

## Mistakes and the rules they produced

Five private repositories run mostly by coding agents, December 2026. Repositories appear only by role. A number is given only where a record holds it. "Not measured" means we do not know whether the fix worked.

| When | Where | What went wrong | What did not hold | What we ended with | Numbers |
|---|---|---|---|---|---|
| Dec 6–7 | content repo | Session-length warnings were ignored. One session ran to about 680 model calls. | Warnings | A hook that blocks tools from 200 calls | Two sessions cost $50.75 before. After: not measured |
| Dec 13–15 | all | Sessions waiting on CI and pull request events burned tokens | Asking agents not to wait (likely) | A hook that denies watch and polling commands | 97% of 1B tokens were cache reads, one thread 74M. After: not measured |
| Dec 22–23 | game A | The push check was slower than the rate of pushes, so most runs never finished | More runners and cancelling old runs were rejected: no verdict | A short check on push, heavy checks in batches | Before: of the last 40 runs, 12 green, 24 superseded, 3 red (the record does not say how the fortieth ended). After, a different measure from the daily data: commits without a verdict (a check cancelled) 110 of 249 (44.2%) on 12–21 Dec, 14 of 51 (27.5%) on 24–28 Dec. Cancellations have other causes too |
| Dec 22–25 | all | Main stayed red while others kept pushing or fixed it in parallel | An alert that reports but does not stop anyone | Push refused while main is red, one owner per breakage, land only tested commits, revert automatically | 8 incidents in an early CI sample (last 1–8 days per repository), median 55 to 517 minutes per repository; recounted over 5–23 Dec: 63 episodes, median 40.2 minutes. Before the fix, 12–21 Dec: 21 episodes (2.1 a day), median 89.7 minutes, 5.9 repository-hours a day, 521 of 569 decided commits (91.6%) green at first try, 67.9% of all 767. After, 26–28 Dec (about 2.5 days, data read around midday on the 28th): 3 episodes (1.2 a day), median 78.9 minutes, 5.6 hours a day, 262 of 266 (98.5%), 88.2% of all 297. More commits are green; red time shows no clear change, and 3 episodes are too few to judge |
| Dec 25 | harness repo, then all | Our own new rules broke the skill sync and main | Adding a rule as a hard failure without trying it on the projects | Try every new rule on all projects first; text checks warn | Main red about 32 minutes, updates blocked about 3 hours. After: not measured |
| Nov 22 – Dec 28 | content repo, harness repo, game A | Checks that looked green and checked nothing: a case check that could not fire, a sync step that exited 0 on a parse error, tests that were never collected | Fixing the one instance | A self-test of the check, a failing wrapper, a runner that collects plain test functions | In game A, 9 of 41 art test files (31 tests) never ran. As of 28 December the last fix was not yet green |
| Dec 13 – 28 | video tool, content repo | "Done" without the work: a task closed by a one-line list edit, a script reported but never committed | Closing on green CI | Check what the commit contains; close only on an explicit finish. A diff check at close is still to do | The real fix arrived 10 days after the task was closed |
| Dec 2 – 18 | game A, video tool, content repo | Merge commits despite a written "no merge commits" rule | The written rule | Rebase only, plus a guard on main | 8, 14 and 11 merge commits in total. Latest: Dec 18, 5, 14 |
| Dec 22 – 26 | video tool, game B | A busy test machine read as red CI | Longer timeouts; it came back | Tests wait for a condition, not for the clock | 4 of 6 failures in one day. After: 25 of 25 runs under CPU load for one test |
| Dec 3 – 24 | all | The full suite ran on every push on shared machines | Skipping docs changes and limiting parallel jobs helped only partly | Quick checks per pull request, heavy ones once per batch, separate quick and heavy machines | 71 branch runs in 7 days in one repository. After: not measured |
| Dec 25–27 | harness repo | A "you look stuck" detector was too noisy to block work | Higher thresholds dropped real signals | It only warns until it is 90% right on 30 or more checked cases | 47% right on 57 signals labelled by a model, on the logs it was tuned on |
| Dec 23 | harness repo | Our rework metric was wrong | Counting any later fix to the same file | Require the same task or the same lines | 62% became 24% (278 of 1,154 commits). A measurement fix, not an improvement |

### Built, then dropped

- **AI review of pull requests**: removed by owner decision after repeated repairs.
- **Dependency bot pull requests**: turned off as noise.
- **Skills as marketplace plugins**: built and removed the same day; estimated skill descriptions cost about 4,400 tokens against 1,850 for copies.
- **A stronger advisor model** (a second model the session consults for advice): $11.56, 31% of the cost of the sessions that used it in one week; replaced by escalation rules in code.
- **Raising timeouts**: a nightly check was still cut at 290 minutes until the work was split.

### What this does not show

Most mechanisms have no "after" number. Several are days old, and some problems are still open. The strongest evidence is that the same mistakes appeared in separate repositories.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
