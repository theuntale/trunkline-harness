# 15 Why we did it differently

Choices where this harness does not do the usual thing: what we decided, why, and when you should choose otherwise. The reasons come from one person with several repositories and a few machines of their own; yours may differ.

## Copies of skills, made by a sync script, not a plugin

- **Decision:** a script copies the listed skills into each repository and opens one pull request per project.
- **Why:** a plugin brought its whole pack into every session and cost more than twice the description tokens in our estimate, while it would have saved almost no pull requests; skills committed in a repository load in cloud sessions. Numbers and limits: [07](07-skills-system.md#why-copies-and-not-a-plugin-install).
- **Choose otherwise when** you do not want to keep a sync script, or most sessions need the whole pack. The process skills here are published as a plugin for that reason.

## CI jobs run one after another

- **Decision:** no parallel jobs; a matrix only with `max-parallel: 1`.
- **Why:** there are few runners, shared by several projects, and parallel jobs starve the others ([05](05-ci-standard.md#sequential)).
- **Choose otherwise when** you have enough hosted runners: a matrix is fine.

## Skills and checks instead of a team of role agents

- **Decision:** no architect, developer or reviewer agents. A subagent exists only for isolation, a fresh eye or parallel work on separate paths.
- **Why:** a role name alone adds cost and repeats what a skill says; rules a tool can check belong to tests and lint ([08](08-skills-catalog.md#d-subagents)).
- **Choose otherwise when** independent pieces of work really run side by side, or a second party must judge a result without seeing how it was made.

## Our own runners first, hosted as the fallback

- **Decision:** CI runs on machines we own; hosted runners take light jobs only, inside the free quota ([05](05-ci-standard.md#runners)).
- **Why:** hosted minutes beyond the quota cost money, and some jobs need a Windows shell, a GPU or a local model.
- **Choose otherwise when** the quota or budget is enough, or you have no machine to keep patched. A public repository must not use your runners at all.

## The "you are stuck" signal only warns

- **Decision:** it tells the agent to stop and check its explanation; it blocks nothing.
- **Why:** 47 % of its signals were real, labelled by a model on the same logs it was tuned on ([03](03-gate-and-hooks.md#stuck-agent-signal)). The bar for blocking is 90 %.
- **Choose otherwise when** you have measured your own detector above your own bar.

## The backlog is a file, not GitHub Issues

- **Decision and why:** [04](04-task-factory.md#why-a-file-not-github-issues).
- **Choose otherwise when** a team already lives in a tracker ([13](13-enterprise-profile.md#your-tracker-stays-the-source-of-truth), not built by us).

## One backlog per project, one view across them

- **Decision:** each repository has its own backlog in one [shared format](backlog-format.md); a dashboard reads them all. There is no central task list.
- **Why:** a claim is a push to the repository where the work happens, a task closes by that repository's commits and CI, and a session needs no access to other projects.
- **Choose otherwise when** most tasks span several repositories, or several people share one priority order: then one tracker serves better.

## The agent does not wait for CI

- **Decision:** after a pull request it ends. After a push to `main` it makes one time-limited verdict call per pushed commit, two per task at most, and never polls ([02](02-workflow.md#one-change-start-to-finish)).
- **Why:** a waiting session burns tokens on every look ([11](11-metrics.md)); automation merges on green and raises an alert on red.
- **Choose otherwise when** a person is working with the agent right now, or nothing else would notice a red result.

## Risk pull requests merge themselves; a red `main` can be reverted by itself

- **Decision:** a [risk change](02-workflow.md#risk-changes) carries a test that pins the risk and goes through a pull request that merges on green CI; the `risk` label is only a marker. Where switched on, a squash-merged pull request that turns `main` red is [reverted automatically](02-workflow.md#automatic-revert).
- **Why:** one owner cannot review every change, so the pinned test and a way back have to carry the weight. Publishing, access and deployment are [not covered by this](14-delegation.md#the-table).
- **Limits:** direct pushes are not reverted, and the effect of automatic revert on real incidents is not measured.
- **Choose otherwise when** more than one person owns the code, users depend on `main`, or a rule requires a second pair of eyes: [require approval](13-enterprise-profile.md).

## For later, not built

AI review of pull requests and dependency update pull requests are **not part of the harness today**. Earlier versions of both were tried and removed ([11](11-metrics.md#built-then-dropped)). A new take on each is in our backlog; it is not built and not tested. Security alerts for dependencies stay on.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
