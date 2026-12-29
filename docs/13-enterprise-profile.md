# 13 Using the harness in a business

**Status: a design.** We run the core harness for one developer with several repositories. We have **not** run it with a team, with human approval of agent changes, or across several teams. The [option for a protected `main`](factory-protected-main.md) has been tried only against a local Git server, not on a hosted repository with required reviews. Treat what follows as a plan to pilot. It claims no compliance and no certification.

The harness is free: Apache-2.0, text only, no paid edition. The coding agent it is written for (Claude Code) and, depending on your plan, parts of your code host are not free.

Platform facts are marked `Checked: 2026-12` and link to official documentation; the GitHub pages were read from stored copies dated November or December 2026. It builds on [10 Security model](10-security-model.md).

## Who this is for

A company that wants agents to do real work on its code: first one small team, then several. It assumes Git, pull requests and a CI system. The documents describe GitHub and GitHub Actions; on another platform the ideas carry over and the details are yours to build.

## Two ways of working

| | Solo (core) | Business |
|---|---|---|
| How a change lands | agent pushes to `main` after the gate | agent works on a branch and opens a pull request |
| Who approves | checks only | a named person |
| Task claims | a commit on `main` | a commit on a separate claims branch |
| `automerge` label | used | not used where a person must approve |
| Automatic revert | optional | stays optional; a revert is also a pull request, decide who approves it |

In the business way the agent never pushes to `main` and never approves or merges its own work. This is a choice you set up, not what the harness does by default: branch protection and required approval enforce it. Give agents their own identity (a GitHub App) so the author of a change and its approver are different accounts.

**The task factory and a protected `main`.** By default the factory pushes its claims to `main`. Where `main` requires pull requests, keep them on a separate branch instead: see [the specification](factory-protected-main.md). Task work then lands by pull request, and a task closes only after the merge with green CI.

## Your tracker stays the source of truth

**A recommendation. We have not built or tested it.** In a company the tasks usually live in Jira, GitHub Issues or Azure DevOps, with its permissions, audit, reports and people who never open the repository. Keep them there. Do not keep the [backlog file](04-task-factory.md#why-a-file-not-github-issues) as a second queue: two sources of truth drift apart.

- The agent reads and takes a task through the tracker, with a service account that has the fewest rights that work: read the items, change status and assignee, comment.
- The pull request names the task number; the tracker closes the item after the merge and green CI.
- Something has to hand each task to one session only: the tracker, or a thin service in front of it that is the only writer. Check before you rely on it (`Checked: 2026-12`, official pages, not tried):

| Tracker | What its documentation gives for a claim |
|---|---|
| Jira Cloud | of [simultaneous transitions](https://developer.atlassian.com/cloud/jira/platform/change-notice-update-in-simultaneous-transitions-issue-api) of one issue only one succeeds. Refusing a later one is up to your workflow: offer the transition from the open status only |
| Azure DevOps | the [work item update](https://learn.microsoft.com/en-us/rest/api/azure/devops/wit/work-items/update) examples send a `test` of the revision number with the change. Confirm that a stale revision is refused |
| GitHub Issues | [adding an assignee](https://docs.github.com/en/rest/issues/assignees) keeps the earlier ones, so it is not a claim. Use the [claims branch](factory-protected-main.md) or a single writer |

Test it the same way as F01 in [12](12-conformance.md#factory): two sessions take one task, exactly one gets it.

## Week one (one repository, one small team)

1. Agree what agents may touch and who reviews: fill in the [delegation table](14-delegation.md#the-table), and check that the agent's environment holds [no production credentials](14-delegation.md#keep-the-damage-out-of-reach).
2. Add the rules block ([templates/claude-block.md](../templates/claude-block.md)). Delete its lines about direct pushes and `automerge`, and add: "Work on a branch and open a pull request. Never push to `main`, never approve or merge your own work. A red `main` is fixed or reverted by pull request too." Say that this also overrides the self-merging pull request steps of the `dev-factory` skill.
3. Build the gate and the deny list: no force push, no secret files.
4. Run the gate in CI on every pull request.
5. Work real tasks on branches; a person reviews every pull request.

At the end of the week write down: changes merged, changes sent back and why, cost. Go on only if the review load is acceptable: agents write faster than people read.

## Later

| When | Add |
|---|---|
| Month one | task backlog, session budget and cost report, team skills, rule that a risky change carries a test; new guards and automation [start in observe](14-delegation.md#turning-new-automation-on) |
| Second team | central skills repository, version channel per repository, one canary repository |
| Several teams | rings of rollout with a stop rule, cost per team with an owner, exceptions with an end date |

An exception is a line with the rule, repository, owner, reason and end date. A disabled guard without one is a finding.

## Free tools and paid controls

Everything the harness itself needs is free. Some controls that **block** (not only detect) depend on a plan you may already have. A substitute never equals the control.

| Control | Needs (Checked: 2026-12) | Free substitute | What the substitute does not cover |
|---|---|---|---|
| Protected `main`, required approval, code owners, required status check | free for public repositories; private ones need a paid GitHub plan (Team: $4 per user per month) | push hook, CI re-check, alert on forced push or merge commit, the team rule that a person merges | nothing stops a person or agent with write access from merging or pushing |
| Human approval before deployment | environments on private repositories need a paid plan; **required reviewers there need Enterprise** | deploy only by a person starting the job | the person is not forced to be a second one |
| Server-side secret blocking | Secret Protection, $19 per active committer per month, available to Team | scan before push and in CI | a secret already pushed is detected, not stopped: rotate it |
| Build provenance | public repositories free; private need Enterprise Cloud | checksums published with a release | does not prove who built the file |
| Audit log beyond the web view | API and streaming need Enterprise Cloud; web events are kept 180 days, git events 7 | git history, claim commits, regular export to your storage | not complete and not tamper-proof |
| Agent policy delivered from a server | Claude Team or Enterprise | a managed settings file deployed by device management | a local administrator can edit it; hosted cloud sessions do not read it |

Sources: [rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets), [environments](https://docs.github.com/actions/deployment/targeting-different-environments/using-environments-for-deployment), [pricing](https://github.com/pricing), [Secret Protection](https://github.blog/changelog/2025-04-01-github-advanced-security-is-here-for-github-team-organizations/), [attestations](https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations/use-artifact-attestations), [audit log](https://docs.github.com/en/enterprise-cloud@latest/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/reviewing-the-audit-log-for-your-organization), [server-managed settings](https://code.claude.com/docs/en/server-managed-settings), [managed settings](https://code.claude.com/docs/en/managed-settings).

## Limits of the agent controls (Checked: 2026-12)

- Hooks and project settings are files the agent can edit. Some cloud sessions do not load them.
- Server-managed settings are a client-side control, not a security boundary; sessions through a third-party model provider or a custom base URL do not receive them, and neither do Cowork and Claude Tag sessions.
- The sandbox runs on macOS, Linux and WSL2, not native Windows. It limits shell commands only and its documentation says it is not a security boundary ([sandbox](https://code.claude.com/docs/en/sandbox-admin-config)).
- Do not treat telemetry export as a complete audit trail. For example, most file reads and edits that a deny rule refuses send no decision event ([monitoring](https://code.claude.com/docs/en/monitoring-usage)).

So the last word belongs to the server side and to people.

## What to check before you adopt

| Question | Answer |
|---|---|
| Licence | Apache-2.0: commercial use, change and redistribution allowed, with a patent grant. When you redistribute, pass on the licence, keep the copyright and `NOTICE` text, and mark changed files. No right to use the names as your brand. See [LICENSE](../LICENSE) and [NOTICE](../NOTICE) |
| Warranty | None. Provided "as is"; see the licence |
| Support | Best effort by one person. No response time, no service level. Plan to own your copy |
| Security reports | See [SECURITY.md](../SECURITY.md) |
| Versions and upgrades | Tagged releases with a changelog. Major: you may have to act. Minor: something new. Patch: fixes. Pin a tag, read the changelog, upgrade one repository first |
| Leaving | Everything lives in your repositories: rules file, settings, scripts your agent wrote, workflows, backlog. Delete them, revoke the automation tokens, remove scheduled jobs. No account with us exists |
| What the authors receive | Nothing. The harness sends no telemetry to us. Its usage log stays on your machines, or goes to a branch of your own repository if you build that step |
| What the model provider receives | Your prompts, the model's answers and whatever code and files the agent reads. See below |

### Data and the model provider (Checked: 2026-12)

From [Claude Code data usage](https://code.claude.com/docs/en/data-usage):

- Commercial accounts (Team, Enterprise, API, third-party platforms): no training on your code or prompts unless you opt in; standard retention 30 days; zero data retention only for qualified Enterprise accounts.
- Personal accounts (Free, Pro, Max): training depends on a user setting; retention is 5 years when training is allowed and 30 days when it is not. **Do not let company code go through personal accounts.**
- Claude Code sends usage metrics by default with the Anthropic API (`DISABLE_TELEMETRY=1` turns them off) and keeps session transcripts in plain text on the machine for 30 days by default (sessions from the desktop app or Cowork are exempt from that limit by default).
- Sending `/feedback` uploads conversation history, code included, and it is kept for 5 years. With a third-party model provider it writes a local file instead.

Your own legal review of the provider's terms is still needed.

## Stop, restore, respond

Write these down before the pilot and rehearse the first two.

1. **Stop all agents:** the dispatcher kill switch, scheduled workflows off, the app installation and tokens revoked. Check that no new commit or run appears.
2. **Restore:** a mirror clone of every repository on storage you control. Check by cloning from it and running the gate.
3. **Leaked secret:** rotate first. Name who may do it. Steps: [14](14-delegation.md#a-secret-leaked).
4. **After an incident:** one page with cause, fix, and the rule or test that now catches it. Damage by an agent: [14](14-delegation.md#the-agent-damaged-something-outside-the-repository).

## Out of scope

Compliance programmes and certification, protection against a malicious administrator, judging whether agent code is correct, data residency and vendor contracts, and who in your company may approve what.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
