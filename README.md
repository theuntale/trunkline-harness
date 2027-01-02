# Trunkline Harness: a software factory harness for AI coding agents

Trunkline Harness helps you run a software factory where AI agents write the code. Agents do the work. Deterministic checks verify it. Humans make the decisions.

It is a written description of a **harness for AI coding agents** such as Claude Code, built for a solo developer with several repositories: a pre-push quality gate and hooks, a task backlog that agents claim from, CI rules, token budgets, agent skills and metrics.

**This repository contains no code and nothing to run.** It is documentation and agent skills, all of it text (plus a few pictures without scripts: SVG and one GIF, and two small JSON manifests that only list the skills): the processes, the rules, the data formats and the wiring between skills, tasks, CI and metrics. The [process skills](plugins/harness-core/skills) can be installed as they are. For the mechanics (gate, task factory, hooks), point your own coding agent at these documents and let it write the scripts for your stack (see [adopting-with-an-agent](docs/09-adopting-with-an-agent.md)). You read what it wrote before you run it; the [security model](docs/10-security-model.md) explains why this is the safer way to take a harness.

> Created by [Anatolii Zhloba](https://github.com/theuntale) ([LinkedIn](https://www.linkedin.com/in/theuntale)). Personal project, best effort. No response time is promised. Not affiliated with any employer. Licence: Apache-2.0.

Reviewing it, as a person or an AI? [Start here](#reviewing-this-repository).

## How the software factory works

Agents are fast and forgetful. The harness replaces memory and discipline with mechanisms: a **gate** that must pass before every push to `main`, a **backlog** that agents claim from one task at a time, **CI verdicts** that agents react to instead of waiting for, **budgets** that stop runaway sessions, **skills** that carry know-how into every project, and **metrics** that show whether any of it works. The human sets goals, answers the questions no tool can check, and reads a short morning digest.

![How the harness works: the owner sets goals; tasks wait in a backlog; a dispatcher starts a fresh agent session for each one; the session claims the task, writes tests then code, passes the gate and pushes to main, or opens a pull request for a risky change; CI runs; on green the pull request merges itself and the backlog row is closed once main is green; on red a pull request is not merged, and a push gets one fix, then a revert; a red CI becomes a better test, rule or skill.](docs/articles/img/00-architecture.gif)

*One task from goal to `main`: first a risky change that merges by pull request, then what happens when CI turns red.*

**New in 1.7:** a [quickstart](docs/quickstart.md) that ends in your first refused push, a rework measure that counts only real repairs and keeps [code apart from graphics](docs/11-metrics.md#core-numbers), and a way to [learn from skill failures and compare skill edits](docs/07-skills-system.md#improving-a-skill-the-loop).

The harness starts at a backlog row. Planning before that (requirements, architecture, splitting into tasks) is yours to choose; [BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD) is one open option, which we have not run together with this harness.

## Who it fits

**Proven here:** one person with several repositories, agents doing most of the implementation, trunk-based work, CI you control.

**Designed for, not yet run by us:** a company team that keeps human review. Agents work on branches and open pull requests, a person approves. Start with [13 Using the harness in a business](docs/13-enterprise-profile.md).

**Poor fit:** a single small repository (the overhead does not pay); a regime that needs certified tooling or a vendor with a support contract; work not built around Git and CI. Hooks and workflow details are written for Claude Code and GitHub Actions.

The harness is free under Apache-2.0, commercial use included, without warranty. The coding agent and some code-host controls are paid.

## What moved

First week of the harness against the last four days (five repositories, December 2026): commits green at first try on main went from 80.5 % (412 of 512) to 97.6 % (367 of 376) of the commits with a result (confirmed green among all commits: 66.3 % to 80.7 %), rework within 48 hours was 29.1 % (412 commits) then and 21.2 % (273 commits) now (two days of data, too few to call it an improvement), while merged pull requests grew from 8.4 to 103.5 a day. It did not all improve: median time from pull request to merge went from 3.6 to 11.4 minutes and the 90th percentile from 30.6 to 259.3 minutes. Period by period, including what got worse: [docs/11-metrics.md](docs/11-metrics.md#what-moved-day-by-day). A before-and-after comparison, not proof.

## Reviewing this repository

### What it is
A specification of a harness plus eight agent skills, all text. The harness code is not here, so it cannot be run or tested from this repository.

### How it works
1. The owner puts tasks in a [backlog table](docs/backlog-format.md); a dispatcher (a scheduled routine, off by default) or a person starts one fresh session per task.
2. The session claims the row with a push to `main` (to a [claims branch](docs/factory-protected-main.md) where `main` takes only pull requests), so a second session is refused. It writes tests first, then code.
3. A **gate** (one check command) must print `OK` before a push. A risky change after the first release goes through a pull request.
4. The session asks for the CI verdict once, never polls. Red on `main`: one fix, then revert the whole try. A red pull request is not merged.
5. A green `main` closes the row. A repeated mistake becomes a test, a rule or a skill through a retro that a session or the owner runs; nothing does this by itself.

### Reading order
[01](docs/01-overview.md) parts and roles, [02](docs/02-workflow.md) one change, [04](docs/04-task-factory.md) queue and verdicts, [03](docs/03-gate-and-hooks.md) gate and hooks, [14](docs/14-delegation.md) what the agent may do, [12](docs/12-conformance.md) what must hold, [10](docs/10-security-model.md) threats. A worked example: [one change, start to finish](docs/articles/03-life-of-one-change.md).

### Claims and how to check them
[12](docs/12-conformance.md) marks each scenario `run`, `run: warns` or `advice` as the author's own statement about a private implementation, and says how far each one has been proven there (Specified to Measured). [10](docs/10-security-model.md) grades controls: prose, warns, detects, blocks, recovers.

| Claim | Specified in | Check |
|---|---|---|
| No push to `main` without a passing check (where the hook loads) | [03](docs/03-gate-and-hooks.md) | G01, G03, G04, G06 (G02 only warns; G05, G07 are advice) |
| One task has one owner, and delivered work is not handed out again | [04](docs/04-task-factory.md#claim-lock) | F01, F08, F09 (F02 only warns) |
| Work reverted by `git revert`, or a paused row, is not marked done | [04](docs/04-task-factory.md#close) | F03, F04, F10 (R01 is advice) |
| The task lock works where `main` refuses direct pushes (local test server only) | [protected `main`](docs/factory-protected-main.md) | F11 |
| No CI run found is pending, not success (a single missing workflow only warns unless set otherwise) | [04](docs/04-task-factory.md#ci-verdict), [05](docs/05-ci-standard.md) | C01-C07 |
| A session is cut off at a model-call limit (where the hook loads) | [06](docs/06-token-economy.md) | S02 |
| Results over one month | [11](docs/11-metrics.md#what-moved-day-by-day) | definitions given; raw data is private |

### What reviewers look for
| Question | Where, or why not |
|---|---|
| Why copies, a file backlog, no waiting, self-merging | [15](docs/15-why-different.md) |
| What may the agent do, and what after a leaked key or damage | [14](docs/14-delegation.md): one table with the strength of each control, stop list, bad days |
| Who it is for, and not | [Who it fits](#who-it-fits), [article 05](docs/articles/05-who-it-is-for.md) |
| Use by a company team | [13](docs/13-enterprise-profile.md): pull requests with human approval, what paid plans add, data and licence questions. A design to pilot, not run with a team |
| Architecture | the picture above, [01](docs/01-overview.md) |
| Quick start and requirements | [Quickstart](docs/quickstart.md), [Try it on an existing repository](#try-it-on-an-existing-repository), [09](docs/09-adopting-with-an-agent.md) |
| Compatibility | Claude Code and GitHub Actions. No matrix of tested versions is kept; a platform fact that depends on a version says so ([03](docs/03-gate-and-hooks.md)) |
| Security and data access | [10](docs/10-security-model.md); what the usage log records: [07](docs/07-skills-system.md#usage-tracking) |
| Tests and evidence | [12](docs/12-conformance.md); nothing here can be run |
| Measured results | [11](docs/11-metrics.md#what-moved-day-by-day) |
| Failure and recovery | [red main](docs/02-workflow.md#red-main), [retry limit](docs/04-task-factory.md#retry-limit), Undo under Try it, [bad days](docs/14-delegation.md#bad-days) |
| Cost | [06](docs/06-token-economy.md), sampled spend in [article 01](docs/articles/01-agents-ran-my-pipeline.md). The text is free; the agent and some code-host controls are paid |
| Versions, changelog, support | [Changelog](CHANGELOG.md); one maintainer, best effort |
| Licence | Apache-2.0: [LICENSE](LICENSE), [NOTICE](NOTICE) |
| Contributing, vulnerabilities | [CONTRIBUTING](CONTRIBUTING.md), [SECURITY](SECURITY.md) |
| Compared with doing it by hand | no controlled comparison; the closest is the week before the harness in [11](docs/11-metrics.md#what-moved-day-by-day) |

### Deliberate choices
- No scripts, hooks or CI here: a stranger's hooks run with your rights. Your agent writes them and you read them ([10](docs/10-security-model.md)).
- For one person or a very small team, trunk-based, without human review of each change. Independent acceptance is advised for sensitive changes. A team that keeps review takes the [pull request way](docs/13-enterprise-profile.md), which we have not run.
- Written for Claude Code and GitHub Actions. Automatic revert, landing and the dispatcher are optional.

### Known limits
- Several protections only warn or are instructions: code brought in by a rebase (G02), stale worker (F02), risk change pushed directly (F05), skip-CI commit (F06), missing workflow (C07), whole-try revert (R01), time limit for a hung check (G05), order of the handover steps (F13), agent weakening its own check (G07).
- A local hook protects only sessions that load it; elsewhere the check is CI, after the push.
- Deployment, money and access are held by instructions only, and so are data deletion and publishing apart from the commands the optional [guard](docs/03-gate-and-hooks.md#guard-for-destructive-commands) knows; it is not a security boundary ([14](docs/14-delegation.md#the-table)). Keep the credentials away from the agent.
- Direct pushes are not reverted automatically. The revert path has little record: [article 01](docs/articles/01-agents-ran-my-pipeline.md) counted no reverts in its period, and the effect of automatic revert is not measured.
- The numbers compare before and after while volume grew; some got worse, and cost per task is not shown ([11](docs/11-metrics.md)).
- No evaluation results are published for the skills.
- The business way has not been run with a team, and the claims branch has not been tried on a hosted repository with required reviews.

## Map

| Doc | What it answers |
|---|---|
| [Quickstart](docs/quickstart.md) | a throwaway repository where a failing check stops a push |
| [01 Overview](docs/01-overview.md) | components, who decides what, how they fit together |
| [02 Daily workflow](docs/02-workflow.md) | one change from claim to green CI; commits, risk changes, red main |
| [03 The gate and hooks](docs/03-gate-and-hooks.md) | the pre-push gate, session hooks, deny lists: behaviour spec |
| [04 Task factory](docs/04-task-factory.md) | backlog, claim lock, dispatcher, CI verdict, close, owner digest |
| [Backlog format BF-v1](docs/backlog-format.md) | the table every tool reads |
| [05 CI standard](docs/05-ci-standard.md) | workflow rules, runners, the batch model, docs-only changes |
| [06 Token economy](docs/06-token-economy.md) | model routing, session budget, accounting, savings ledger |
| [07 Skills system](docs/07-skills-system.md) | one central skill repo, sync into projects, intake, usage tracking |
| [08 Skills and agents catalog](docs/08-skills-catalog.md) | every skill family, what it is for, how it is wired to tasks; subagent roles |
| [09 Adopting with an agent](docs/09-adopting-with-an-agent.md) | build order, prompts to give your agent, acceptance tests for the result |
| [10 Security model](docs/10-security-model.md) | threats, what the harness guards, what it cannot |
| [11 Metrics](docs/11-metrics.md) | KPIs, rework, digest, dashboard |
| [12 Conformance](docs/12-conformance.md) | what a working harness must do, how to test it, what to look at from outside |
| [13 Using the harness in a business](docs/13-enterprise-profile.md) | team adoption with human review: first week, paid controls, data, stop and restore |
| [14 What the agent may do, and bad days](docs/14-delegation.md) | which actions are the agent's, what holds each, when it asks, leaked secret, damage, undo |
| [15 Why we did it differently](docs/15-why-different.md) | the unusual choices: decision, reason, when to choose otherwise |
| [Task factory on a protected `main`](docs/factory-protected-main.md) | claims on a separate branch: behaviour and acceptance tests |
| [Article: three weeks of agents running a pipeline](docs/articles/01-agents-ran-my-pipeline.md) | the numbers behind the harness, with the period and the method of each |
| [Article: what an agent harness is, in plain words](docs/articles/02-the-shape-of-an-agent-harness.md) | the parts of a harness, told as a restaurant kitchen |
| [Article: one change, start to finish](docs/articles/03-life-of-one-change.md) | the route of one task, and what each step prevents |
| [Article: keeping cost and repeated mistakes under control](docs/articles/04-cost-and-repeated-mistakes.md) | session limit, skills, a few numbers |
| [Article: who this is for, and who it is not for](docs/articles/05-who-it-is-for.md) | honest fit, the smallest useful start |
| [Templates](templates/) | `CLAUDE.md` block, task row and file, handoff, dispatcher stub |
| [Changelog](CHANGELOG.md) | what changed in each version |

## Install the skills

Eight process skills in one plugin, `harness-core`. They are instructions for an agent, not programs. Read them before you install: a skill changes what your agent does. You can install them at any point, also before you have any scripts. Let your agent write its own only for what is not here, mostly your domain and your project's own steps ([prompt](docs/09-adopting-with-an-agent.md#prompts-to-give-your-agent)).

In Claude Code:

```
/plugin marketplace add theuntale/trunkline-harness
/plugin install harness-core@trunkline-harness
```

Or copy the folders you want from [plugins/harness-core/skills](plugins/harness-core/skills) into your project's `.claude/skills/`. What each skill does: [08](docs/08-skills-catalog.md). What it needs from your project (the gate is your one check command that prints `OK`):

| Skill | Needs from your project |
|---|---|
| `process-awareness`, `session-retro` | nothing, works at once |
| `handoff` | a git remote the next session can fetch, and the gate |
| `long-jobs` | a way to start a job detached with a log file |
| `skill-improvement` | the repository or folder where your skills are edited, and the gate |
| `engineering-standard` | the gate, a push hook that enforces it, CI |
| `ci-workflows` | GitHub Actions, the gate, a workflow checker |
| `dev-factory` | a backlog table, the gate, a claim command, a CI verdict per commit |

Related repositories: [scriptless-devops-skills](https://github.com/theuntale/scriptless-devops-skills) (debugging, verification, review, documentation, DevOps and security) and [trunkline-harness-inspector](https://github.com/theuntale/trunkline-harness-inspector) (a read-only review of an agent setup).

## Try it on an existing repository

Start read-only. Nothing below changes your repository until step 2. What a later revert does not remove is listed under **Undo**.

**You need:** Git, a coding agent that supports project rules and hooks (written for Claude Code; adapt otherwise), and for the CI parts a GitHub repository with Actions and the `gh` CLI. Your agent writes any scripts, in a language you choose, and you read them before running. First take [production credentials out of its reach](docs/14-delegation.md#keep-the-damage-out-of-reach).

1. **Audit, read-only.** Give your agent [01 Overview](docs/01-overview.md), [03](docs/03-gate-and-hooks.md), [05](docs/05-ci-standard.md) and [11](docs/11-metrics.md), and ask: "Compare this repository with these documents. List what already exists (a check command, a push hook, CI verdicts, a backlog) and what is missing. Change nothing and write no files." You get a gap list and nothing else.
2. **Rules block, on a branch.** Add the block from [templates/claude-block.md](templates/claude-block.md) to your `CLAUDE.md` on a new branch. It is text only; delete the lines about tools you have not built yet. Work one task with it before going further.
3. **Gate.** Follow step 2 of the [build order](docs/09-adopting-with-an-agent.md) with the gate prompt there. Test it on a throwaway repository first: a failing check must block a push.
4. Go on in the order of that document, one step per day, and stop whenever it already gives you what you need. The first four steps of the build order hold most of the safety value.

**Undo.** Steps 1 to 3 change only files in your repository: revert the commit or delete the branch. Later steps also create things that a revert does not touch:

| What | How it goes away |
|---|---|
| `CLAUDE.md` block, agent settings and hooks, scripts, workflow files (with their schedules) | revert the commit |
| CI secrets and tokens | delete the secret in the repository settings, and revoke the token or app where it was issued |
| routines scheduled on the agent platform | delete them on the platform |
| self-hosted runners | stop the service on the machine and remove the runner in the repository or organisation settings |
| repository settings (rules, Actions permissions, auto-merge) | set them back by hand; note the old values before you change them |
| issues, labels, pull requests, branches and tags made by automation | close or delete them (release tags `v*` stay); a revert leaves them |
| an installed plugin | `/plugin uninstall` in Claude Code |

If a hook misbehaves, remove its entry from the settings file and the agent runs as before.

**On a work repository:** hooks, settings and CI files are shared team files. Ask your team before changing them, and check your employer's rules on AI tools.

## Licence

Apache-2.0, see `LICENSE` and `NOTICE`.

## Pictures

The animated pictures in [docs/articles/img](docs/articles/img) are SVG files with CSS animation only: no scripts, no external references. They were made with AI and, except `05-shift-limit.svg` and `06-fit-and-first-steps.svg`, carry an embedded Content Credentials (C2PA) block that says so. It is left in on purpose and is not hidden. Those two were edited by hand afterwards, so their blocks no longer matched the files and were removed.

The overview picture `00-architecture.gif` is a GIF made with AI and, like the others, carries an embedded Content Credentials (C2PA) block that says so.

The chart `08-harness-daily.svg` is a static SVG drawn from the numbers in [11](docs/11-metrics.md#what-moved-day-by-day).

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
