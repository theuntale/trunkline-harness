# trunkline

A written description of a **harness for working with coding agents**: how a solo developer with several repositories lets agents do the work while the human only decides.

**This repository contains no code and nothing to run.** It is documentation and agent skills, all of it text (plus a few SVG pictures with CSS animation and no scripts, and two small JSON manifests that only list the skills): the processes, the rules, the data formats and the wiring between skills, tasks, CI and metrics. The [process skills](plugins/harness-core/skills) can be installed as they are. For the mechanics (gate, task factory, hooks), point your own coding agent at these documents and let it write the scripts for your stack (see [adopting-with-an-agent](docs/09-adopting-with-an-agent.md)). You read what it wrote before you run it; the [security model](docs/10-security-model.md) explains why this is the safer way to take a harness.

> Created by [Anatolii Zhloba](https://github.com/theuntale) ([LinkedIn](https://www.linkedin.com/in/theuntale)). Personal project, best effort. No response time is promised. Not affiliated with any employer. Licence: Apache-2.0.

## The idea in one paragraph

Agents are fast and forgetful. The harness replaces memory and discipline with mechanisms: a **gate** that must pass before every push, a **backlog** that agents claim from one task at a time, **CI verdicts** that agents react to instead of waiting for, **budgets** that stop runaway sessions, **skills** that carry know-how into every project, and **metrics** that show whether any of it works. The human sets goals, answers the questions no tool can check, and reads a short morning digest.

## Who it fits

Good fit: one person (or a very small team) with several repositories, agents doing most of the implementation, trunk-based work, CI you control, cost sensitivity.
Poor fit: large teams that need human code review on every change, strict compliance regimes, a single small repository (the overhead does not pay), anything not built around Claude Code and GitHub Actions unless you adapt it (the ideas carry over; the hook and workflow details do not).

## Map

| Doc | What it answers |
|---|---|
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

Or copy the folders you want from [plugins/harness-core/skills](plugins/harness-core/skills) into your project's `.claude/skills/`. Several skills expect a gate command, a backlog or a CI verdict in your project; each says what to do when one is missing. What each skill does: [08](docs/08-skills-catalog.md).

Related repositories: [scriptless-devops-skills](https://github.com/theuntale/scriptless-devops-skills) (debugging, verification, review, documentation, DevOps and security) and [trunkline-harness-inspector](https://github.com/theuntale/trunkline-harness-inspector) (a read-only review of an agent setup).

## Try it on an existing repository

Start read-only. Nothing below changes your repository until step 2, and every step is one commit you can revert.

**You need:** Git, a coding agent that supports project rules and hooks (written for Claude Code; adapt otherwise), and for the CI parts a GitHub repository with Actions and the `gh` CLI. Your agent writes any scripts, in a language you choose, and you read them before running.

1. **Audit, read-only.** Give your agent [01 Overview](docs/01-overview.md), [03](docs/03-gate-and-hooks.md), [05](docs/05-ci-standard.md) and [11](docs/11-metrics.md), and ask: "Compare this repository with these documents. List what already exists (a check command, a push hook, CI verdicts, a backlog) and what is missing. Change nothing and write no files." You get a gap list and nothing else.
2. **Rules block, on a branch.** Add the block from [templates/claude-block.md](templates/claude-block.md) to your `CLAUDE.md` on a new branch. It is text only; delete the lines about tools you have not built yet. Work one task with it before going further.
3. **Gate.** Follow step 2 of the [build order](docs/09-adopting-with-an-agent.md) with the gate prompt there. Test it on a throwaway repository first: a failing check must block a push.
4. Go on in the order of that document, one step per day, and stop whenever it already gives you what you need. The first four steps of the build order hold most of the safety value.

**Undo.** Revert the commit or delete the branch of any step. The harness lives only in files of your repository (`CLAUDE.md`, the agent's settings file, a script folder, workflow files). Steps 1 to 3 install nothing elsewhere; later steps add CI workflows, a CI token (secret) and scheduled jobs, which you remove the same way. If a hook misbehaves, remove its entry from the settings file and the agent runs as before.

**On a work repository:** hooks, settings and CI files are shared team files. Ask your team before changing them, and check your employer's rules on AI tools.

## Licence

Apache-2.0, see `LICENSE` and `NOTICE`.

## Pictures

The animated pictures in [docs/articles/img](docs/articles/img) are SVG files with CSS animation only: no scripts, no external references. They were made with AI and, except `05-shift-limit.svg`, carry an embedded Content Credentials (C2PA) block that says so. It is left in on purpose and is not hidden. The fifth picture was edited by hand afterwards, so its block no longer matched the file and was removed.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
