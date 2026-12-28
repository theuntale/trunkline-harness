---
name: engineering-standard
description: "The working standard for agent-written changes on a trunk: flow of one change, gate before push, commit format, risk changes, review levels, long jobs, branch hygiene. Use when unsure how to commit, push, review or set up checks, or when starting a project. Not for taking a backlog task (dev-factory)."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/trunkline-harness"
---

# Engineering standard

The project's instruction file carries the short rules; this is the detail. Where the project's own rules differ, they win.

## Flow of one change
1. Small commits on a short branch or the session branch.
2. Fetch and rebase on the default branch.
3. Run the gate (one command: `OK`, or the failing step's last lines). While fixing, rerun only the failing part.
4. Risk change: add a test that pins the risk before the push.
5. Push only when the gate passed on this exact tree. A hook should refuse otherwise; never bypass it.
6. Red CI from your push: fix once or revert your own commit, in the same session.

Never force-push shared branches, never move a release tag. Delete a merged branch; leave no pushed branch behind without telling the owner.

## Commits
`type(scope): imperative summary`, at most 72 characters; types feat, fix, refactor, perf, test, docs, build, ci, chore. Task ID in the scope. The body says why.

## Risk changes
Stored or wire formats, settings schemas, CI, dependencies, permissions, architecture, a public release, more than about 400 changed lines of non-test code, or anything that needs an owner decision.

## Review levels
| Level | When | How |
|---|---|---|
| 0 | every push | gate and CI, secret scan |
| 1 | risk change | a pinning test: contract, migration, golden output, schema |
| 2 | design no tool can check | a fresh-context review |
| 3 | owner decision | ask |

Use a model only for what no tool can check. A concern that reviews keep raising gets a tool in the gate. For review and branch detail see `review-checklist` and `git-trunk-flow` in [scriptless-devops-skills](https://github.com/theuntale/scriptless-devops-skills).

## Local first
Deterministic work runs as commands, not as model reasoning: checks, formatters, search, code generation. Read tails and summaries, never whole logs.

## Third-party code
No new vendored script, download link or unpinned dependency without review and a pin (commit SHA, or version and hash). Check the licence and record it.

## Saved formats and unfinished work
Read `references/change-practice.md` when a change touches a stored format or cannot land in small steps.

## Done when
The gate passed on the pushed tree, CI is green or its pending state is reported, and risk changes have their pinning test.

## Stop when
A step needs force, a skipped check or an owner decision: report it instead.
