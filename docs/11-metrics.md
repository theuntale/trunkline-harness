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
| **Rework rate** | commits made by an agent (trailer with the agent name or session) that within 48 h are reverted (`This reverts commit`) or followed by a `fix` commit that touches the same file and either carries the same task ID or edits the same changed lines (overlapping files alone gave a false 62 %: a measuring error); per model, project and week. Fix commits are not counted as base, only as the signal. Squash merges lose the model name, so compare by project and week too |
| CI red-after-push | agent commits whose own check runs finished red |
| Claim to green time | claim commit to green CI of the task commit |
| Queue time p90 | wait for a runner per workflow |
| Cancelled share | share of self-hosted minutes spent on cancelled runs |
| Hosted minutes | billable GitHub-hosted minutes against the free quota |
| Owner queue | `needs-owner` rows and issues, with age |
| Skill usage | activations, problem marks, unused 14/60 days |
| Repeating failure signatures | tool failures seen in 3+ sessions |

Our rework rate is not the industry "deployment rework rate" (unplanned releases caused by a production incident), and CI red-after-push is not the industry change-fail rate (service degraded after release). Do not quote one as the other. The nearest we lack is recovery time after a red `main` (first red `main` CI after a push to the next green), which tells whether auto-revert works; it is proposed, not yet measured.

## Digest

Daily for the owner: done tasks (sha, CI), reverts and blocked rows, owner queue, red or pending main, tokens and cost, strong-model sessions with titles, one proposed process change with its measured reason. Weekly standing issue: KPI table for 7 days, PRs stuck without `automerge` or `needs-owner`, risk audit.

## Dashboard

A small web page on a machine you own reads: the factory status JSON of each repo, token daily files, usage events, rework, CI history snapshots (daily, because the platform keeps limited history), runner list, KPI history, hosted minutes. Rule: a metric appears only if it can be computed from files and the CI API; no manual entry. Telemetry from sessions can be added through the platform's OpenTelemetry export to a local collector.

## Using the numbers

Change a rule only with a measured reason (e.g. "fixed context grew to 45k, trim `CLAUDE.md`"); after the change, the savings ledger reports its effect. Two weeks of history are the minimum before drawing conclusions. Never set a metric as a target (it stops measuring), never read one number alone, never compare different projects with each other, and do not spend more on measuring than on improving.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
