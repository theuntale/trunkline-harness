# 09 Adopting with an agent

There is no installer and no code to download. The process skills can be installed as text (see the [README](../README.md#install-the-skills)). For everything that runs, you give these documents to your own coding agent, it writes the scripts for your stack, and you review them before anything runs. Treat the output as untrusted code until read.

## Build order (each step is useful alone)

Before step 1, take production credentials and delete rights out of the agent's environment ([14](14-delegation.md#keep-the-damage-out-of-reach)).

| Step | Build | Done when |
|---|---|---|
| 1 | Managed block in `CLAUDE.md` ([template](../templates/claude-block.md)) | the agent follows trunk flow and commit format |
| 2 | **Gate**: `check` prints `OK` or a short failure summary; push hook with stamp ([03](03-gate-and-hooks.md)) | a push without a green check is refused; commit, rebase, `check`, push works |
| 3 | Deny list and secrets guard in settings | force push, tag moves, secret reads are refused |
| 4 | CI verdict command and CI standard checker ([05](05-ci-standard.md)) | verdict exit codes 0/1/2; checker prints `OK` on your workflows |
| 5 | Backlog format and factory `next/claim/ci/close` ([04](04-task-factory.md), [BF-v1](backlog-format.md)) | two sessions claim the same row, one gets `TAKEN`; a third failure blocks a row |
| 6 | Budget hook and gate ([06](06-token-economy.md)) | the model is reminded at 60 calls and blocked at 200 |
| 7 | Token accounting: `line`, `daily` | a task's final report ends with a token line |
| 8 | Skills repo and sync; a few process skills ([07](07-skills-system.md), [08](08-skills-catalog.md)) | `sync --check` is green; a typed `/skill` loads |
| 9 | Alerts, automerge, owner digest workflows | red main opens one issue; a labelled PR merges itself |
| 10 | Dispatcher routine, `dispatch: off` first | `dispatch` prints SKIP or GO; turn on for one project |
| 11 | Metrics and dashboard ([11](11-metrics.md)) | rework and KPI numbers appear |

Stop after any step if it already gives what you need. Steps 1-4 alone are most of the safety value.

## Prompts to give your agent

Replace the bracketed parts. One prompt per session, review the diff, run its tests.

**Gate.** "Read docs/03-gate-and-hooks.md. Write `gate.py` in Python 3 standard library only, for a repo whose check command is `[cmd]`. Implement `check`, `hook` and the stamp. Output contract: `OK` or the failing command, the log path, up to 25 distinct error lines and the last 15 lines. Follow the defaults table for the hook. Write tests first, including: a failed check leaves no stamp, a dirty working tree (a modified or untracked file) fails the check and leaves no stamp, a forced push is denied, a commit reworded to a bad subject after the check is refused, `check; push` with a failing check is refused, the gate run after the commit stamps the tree that is pushed, a push without a stamp is refused, and with no interpreter or no script available `git push` is refused (exit code 2) while `ls` and `git commit` still run. Then break the guard once on purpose (make it allow everything) and confirm that tests fail. No network access other than the red-main lookup, no file writes outside the repo and a stamp file, no `eval`, no shell strings built from input."

**Deny list (step 3).** "Read docs/03-gate-and-hooks.md, sections 'Push hook rules', 'Defaults the hook needs' and 'Settings written by sync'. Add deny rules to the project's agent settings for force pushes, tag moves and deletes and the secret files, and extend the hook's tests to them. Keep every key already in the settings file. Show the diff; change nothing outside the repo."

**Guard for destructive and outward commands (optional, after step 3).** "Read docs/14-delegation.md and the guard section of docs/03-gate-and-hooks.md. List the commands in this repository and its CI that delete data or infrastructure, deploy, publish or send something (for example `terraform destroy`, `kubectl delete`, `DROP`, `gh repo delete`, publish commands). Show me the list, then add `ask` or `deny` rules for them to the project's agent settings, keeping every key already there. Try each rule once with a harmless call, in an interactive and in an unattended session, and report what really happened and what still gets through. Change nothing outside the repo."

**CI verdict and checker (step 4).** "Read docs/05-ci-standard.md and the `ci` row of docs/04-task-factory.md. Write `ci [sha] [--wait]` (exit 0 success, 1 failure with the failing lines, 2 pending, cancelled, none or blocked; GitHub only through the `gh` CLI) and a checker for rules W1-W16 that prints `OK` or one line per finding. Tests use recorded API responses and sample workflow files, one passing and one failing per rule."

**Factory (step 5).** "Read docs/04-task-factory.md and docs/backlog-format.md. Write `factory.py` with `deps`, `next`, `claim`, `sync`, `release`, `pause`, `fail`, `dispatch`, `ci`, `lint`, `status`, `close` (`ci` may exist from step 4). Stdlib only; GitHub access only through the `gh` CLI. Tests use a temporary git repo with a bare remote; cover the double-claim race, `close` leaving a row open while CI is not green, and the third `fail` blocking a row."

**Budget hook.** "Read docs/06-token-economy.md. Write the PostToolUse and PreToolUse budget hooks reading the session transcript incrementally. Swallow every internal error (a hook must never break a session). Tests for each threshold and for the allowed-tools list past the block."

**Skill** (for one that is not published, or to adapt one that is). "Read docs/07 and docs/08, entry [skill]. Write SKILL.md under 5 KB with a description up to 500 characters in third person. First write 3 realistic tasks plus one should-not-trigger prompt and note where you fail without the skill; keep only what fixes those failures."

## Acceptance of the whole adoption

Go through the [conformance table](12-conformance.md) in a throwaway repo.

## Adapting

Replace GitHub Actions or Claude Code only if you re-implement the same verdict lines and hooks. The documents describe behaviour, not tool names, wherever possible; where they name a tool it is because the behaviour depends on it (PreToolUse and PostToolUse hooks, transcript format, `gh api`).

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
