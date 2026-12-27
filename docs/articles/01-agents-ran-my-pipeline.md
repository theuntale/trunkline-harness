# I let AI agents run my dev pipeline for three weeks. Here is what the numbers say.

Most writing about AI coding agents is about prompts. This one is about the thing around them: the harness.

For about three weeks I ran five repositories (a strategy game, a video-editing tool, a multiplayer game server, a YouTube channel repo and the harness itself) with Claude Code agents making most of the commits. What kept it from turning into a mess was not a smarter model. It was a handful of boring, deterministic rules enforced by checks instead of prose. This repository describes that harness in documents, with no code, so you can read it before you trust it.

**Period and sources.** All numbers below cover 5 to 23 December 2026 unless a line says otherwise. Git and GitHub numbers are measured over the whole period. CI numbers are measured on a shorter slice (see section 1). Token numbers cover only the cloud sessions of one coordinating project, not my own PC sessions, so total spend is understated. I mark each number as measured or estimated, and I list what I could not measure.

| What | Number | Kind |
|---|---|---|
| Commits to trunk, five repos | 2,094 | measured |
| Merged pull requests | 629 | measured |
| Agent sessions | up to about 1,100 (a session that touched two repos counts twice) | upper bound |
| Revert commits | 0 | measured |

## 1. Prose rules rot, gates do not

My first standard was a long `CLAUDE.md`. Agents followed it about as well as people follow a wiki. The fix was to turn each rule into a check that can fail: one `check` command that runs lint, tests, a coverage ratchet and a few contract tests, and a push hook that refuses to push unless it printed `OK`. If a rule cannot be checked, I stopped calling it a rule.

- 490 of 505 pushes to `main` were green on the first CI run (97%). This is a sample: the Actions API returns at most 1,000 runs per repository, so it covers the last 1 to 8 days per repository (earliest run in the sample: 15 to 22 December).
- 971 of 1,008 pull-request runs were green (96%); 25 of the 37 failures came from one repository.
- The rule registry has 42 rows: 30 enforced by code, hooks, CI or tests, 10 prose-only with a written reason why no tool can check them, 2 still to do.
- Not measured: how often the gate failed before a push. Attempts were not logged, so I have no before and after for the gate itself. That is a lesson in itself: log the thing you are about to tune.

## 2. One task, one thread, one trunk

Agents are cheap, merge conflicts are not. The factory model: one backlog row per task, a claim command so two agents cannot take the same row, trunk-based commits, no long-lived branches, and no waiting on CI inside a session. A session pushes, checks CI once, writes a short report and ends.

- 605 of 629 pull requests (96%) were merged by automerge. 168 (27%) carried a `risk` label, which is only a marker; they also merge on green.
- Median time from opening to merge was between 3 and 26 minutes depending on the repository. The 90th percentile was 38 to 570 minutes, which is the tail of pull requests waiting for a runner or for me.
- 334 of 2,094 commits (16%) were `fix` commits. There were no reverts.
- I saw 8 red-`main` incidents in the CI sample. Median time to green per repository was 55 to 517 minutes, the longest 986 minutes, mostly overnight. This is the number I like least, and the reason I added an automatic revert of a breaking change on `main`.

## 3. Measure tokens like cloud spend

Tokens were the real cost and nobody was watching them. Every session is logged: model, tokens, cache hits, tool calls. A task's final report ends with one cost line.

- Sampled spend: about $335 to $355 at API list prices, across 217 sessions (6 to 22 December). The two figures differ because 12 sessions have two snapshots; I did not deduplicate them.
- Model mix by dollars: Sonnet 84%, Opus 16%, Haiku under 0.1%.
- The share of spend on the largest model was 73% from 6 to 11 December and 0% from 12 to 22 December, after I made the mid-size model the default and allowed the largest one only for design work or after two failed tries. The first week has sparse data, so treat the 73% as rough.
- Cost per merged pull request in the skills repository fell from about $2.81 (6 to 11 December) to $1.84 (12 to 18) to $0.79 (19 to 22, partial). This is an estimate: spend covers the sampled sessions of one project, pull requests cover the repository. Across all five repositories the figure is between roughly $0.5 and $1.7 per merged pull request.
- Other habits that came out of the logs: hand a long session off at about 100 tool calls; use scripts, not the model, for lint, search and code generation.

## 4. Rework is the metric that matters

Commits, lines and tasks per day are vanity numbers for agents. The number to watch is rework: a change that needs a follow-up fix or a revert soon after.

My first version of the tool said 62% over 48 hours. It was wrong in an instructive way: it counted any later fix that touched the same file, including synced boilerplate and backlog edits. After excluding copies and bookkeeping files, and requiring the fix to share a task id or the very lines of the original change, the number was **24%: 278 of 1,154 agent-made commits**, five repositories, 5 to 23 December. Per repository: 30%, 22%, 7%, 36% and 7%.

That is high, and it is honest: roughly one agent commit in four needed a real follow-up fix within two days. It exposed vague backlog rows, bad prompts and flaky tests better than any review did. The line numbers used to match a fix to its original commit are approximate. This is not the industry "deployment rework rate" or "change fail rate"; do not compare them.

## 5. Do not run strangers' code on your own machines

My runners are my own PCs. That is fine for private repositories and a bad idea for a public one: a pull request from a stranger can run code on your hardware. The [security model](../10-security-model.md) says where the line is. This repository has one workflow, a pinned secrets scan on a GitHub-hosted runner.

## What did not work

- The first rework number (62%) was a measuring error, not a result.
- Several parts were added and later removed everywhere: an automated review step, automatic dependency-update pull requests, and matrix CI jobs.
- Sessions that stay open to watch CI. I stopped doing that: a session that polls burns tokens doing nothing. It now pushes, checks once, reports and ends.
- No logging of gate attempts (see section 1).

## What is in this repository

Documents only: the workflow, the gate and hooks, the task factory, the CI standard, token accounting, the skills system, a security model and metrics definitions, plus templates. There is nothing to run. Give the documents to your own coding agent, let it write the scripts for your stack, and read them before you run them. A short path to try this on an existing repository is in the [README](../../README.md#try-it-on-an-existing-repository).

## Takeaways

1. Turn every rule into a check that fails.
2. Trunk, claims, short sessions.
3. Track cost and rework per task before you tune anything.
4. Keep agents away from self-hosted runners on public repositories.

If you run agents on real repositories and want to compare numbers, open an issue here. This is a personal project; replies are best effort.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
