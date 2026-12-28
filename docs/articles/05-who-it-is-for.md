# Who this is for, and who it is not for

A harness takes time to build and attention to keep. This article says plainly who gets that back, who does not, and what the smallest useful version is.

**Two words first.**
- *Harness*: everything around the agent that is not the agent: checks, rules, task list, limits, numbers.
- *Trunk-based work*: everyone, person or agent, saves small changes to one shared version, instead of keeping long side versions.

## Who it fits

One person, or a very small team, with several projects, where agents write most of the code, and where you control the test server and watch the cost.

The reason is simple. One person cannot read every change from five projects, so the checks have to do the reading. Agents are cheap, but two agents editing the same thing is expensive, so tasks get claimed. And with no team to remember the rules, the rules have to be enforced by machines.

## Who it does not fit

- **Large teams where a named person must review every change.** This setup replaces per-change approval with automatic checks. If your company requires a reviewer, you will be fighting it.
- **Strict compliance.** Direct saves to the shared version, automatic merges and automatic undos are things an auditor may refuse.
- **One small project.** The effort does not pay back. A good check command and a short instructions file give most of the value.
- **Setups not built on Claude Code and GitHub Actions.** The ideas carry over (checks instead of reminders, one task per session, never wait). The details do not.

Honest limits: it makes wrong work cheap to catch and cheap to undo, and does not make it right. It is not a sandbox. Parts of it do not load in cloud sessions that touch many projects, so the server-side check carries more weight there. And the numbers in the public documents come from one person's projects over a few weeks. They show a method, not a promise.

![Left: it fits one person or a very small team with three or more repositories where agents write most of the code. It does not fit big teams with mandatory review, strict compliance, or one small repository. Right: eleven build steps in a row; steps 1 to 4 are most of the safety value, so you may stop there.](img/06-fit-and-first-steps.svg)

## The smallest useful version

The adoption guide lists eleven build steps, each useful alone. The first four give most of the safety:

1. A short block of rules for the agent.
2. A gate: one command that says `OK` or shows what failed, and a guard that refuses a push without it.
3. A deny list: no forced pushes, no reading secret files.
4. A command that asks the test server "did it pass?" and a checker for your test setup.

Add the rest (task list, session limits, skills, alerts, daily summary) only when you feel the lack of it.

## How to adopt it without installing strangers' code

The main repository has no scripts, on purpose. A harness runs with your permissions and touches every project, so it is exactly the kind of software that deserves suspicion. So you get the description, and your own agent writes the code. You read it, try it in a throwaway project, and start with four checks (the full list is the [conformance table](../12-conformance.md)): a broken change is refused; two agents cannot take one task; a red main opens one alert; a runaway session is stopped.

## Two companion repositories

**A reviewer for the harness you already have.** `trunkline-harness-inspector` is one skill, in plain text, that looks at your setup and returns a report. It asks what happened and not just what exists: is main really green, does a written rule have a machine behind it, what did a task cost. It lists what you do *not* need. It is instructed to change nothing, but that is an instruction, not a lock, so read what it does and run it on a clean copy.

**Skills for infrastructure work.** `scriptless-devops-skills` is a set of skills for DevOps and defensive security, again without scripts. A skill describes what a good script must do (try first without changing anything, keep secrets out of commands, note how to roll back) instead of shipping one.

Both are personal projects, best effort.

## A short guide

- Solo or two people, three or more projects, agents write most code: build steps 1 to 4 this week.
- One project: write a good check command and short instructions, and stop.
- A team with mandatory review or compliance: take the parts that do not touch approval (one task per session, no waiting, cost tracking, skills).
- You already have a harness: have it reviewed before adding more.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
