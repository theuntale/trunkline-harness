---
name: engineering-standard
description: "The working standard for agent-written changes on a trunk: flow of one change, gate before push, commit format, risk changes, review levels, branch hygiene. Use when unsure how to commit, push, review or set up checks, or when starting a project. Not for taking a backlog task (dev-factory)."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/trunkline-harness"
---

# Engineering standard

The project's instruction file carries the short rules; this is the detail. Where the project's own rules differ, they win.

## Flow of one change
1. Tests, then code. While fixing, rerun only the failing part.
2. Risk change: add a test that pins the risk.
3. Changelog line, then commit (small commits; a branch is pushed only for a pull request).
4. Fetch and rebase on the default branch.
5. Run the gate (one command: `OK`, or the failing step's last lines).
6. Deliver only when the gate passed on this exact tree; a hook should refuse otherwise, never bypass it. A risk change after the first release goes through a pull request ([Delivery](https://github.com/theuntale/trunkline-harness/blob/main/docs/02-workflow.md#delivery)).
7. Red CI from your push: fix once or revert all your commits of this try (newest first, one push), in the same session.

Where `main` takes only pull requests, every change goes through one and a person merges it: never push to `main`, never approve your own work.

Never force-push, never move a release tag. Delete a merged branch; leave no pushed branch behind except the branch of an open pull request.

## Commits
`type(scope): imperative summary`, at most 72 characters; types feat, fix, refactor, perf, test, docs, build, ci, chore. Task ID in the scope. The body says why. A commit with a task ID ends with the trailers `Task: <ID>` and `Claude-Session: <session link or ID>`; a gate built to this standard refuses it without them.

## Risk changes
What counts as one is a single list: [Risk changes](https://github.com/theuntale/trunkline-harness/blob/main/docs/02-workflow.md#risk-changes). A project's own list wins.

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
A step needs force, a skipped check or an owner decision, would destroy something or leave the project, or a hook or permission rule refused it: report it instead of doing it another way.
