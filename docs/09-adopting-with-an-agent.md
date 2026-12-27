# 09 Adopting with an agent

There is no installer and no code to download. You give these documents to your own coding agent, it writes the scripts for your stack, and you review them before anything runs. Treat the output as untrusted code until read.

## Build order (each step is useful alone)

| Step | Build | Done when |
|---|---|---|
| 1 | Managed block in `CLAUDE.md` ([template](../templates/claude-block.md)) | the agent follows trunk flow and commit format |
| 2 | **Gate**: `check` prints `OK` or a 60-line tail; push hook with stamp ([03](03-gate-and-hooks.md)) | a push without a green check is refused; a chained `check && push` works |
| 3 | Deny list and secrets guard in settings | force push, tag moves, secret reads are refused |
| 4 | CI verdict command and CI standard checker ([05](05-ci-standard.md)) | verdict exit codes 0/1/2; checker prints `OK` on your workflows |
| 5 | Backlog format and factory `next/claim/ci/close` ([04](04-task-factory.md), [BF-v1](backlog-format.md)) | two sessions claim the same row, one gets `TAKEN` |
| 6 | Budget hook and gate ([06](06-token-economy.md)) | the model is reminded at 60 calls and blocked at 200 |
| 7 | Token accounting: `line`, `daily` | a task's final report ends with a token line |
| 8 | Skills repo and sync; a few process skills ([07](07-skills-system.md), [08](08-skills-catalog.md)) | `sync --check` is green; a typed `/skill` loads |
| 9 | Alerts, automerge, owner digest workflows | red main opens one issue; a labelled PR merges itself |
| 10 | Dispatcher routine, `dispatch: off` first | `dispatch` prints SKIP or GO; turn on for one project |
| 11 | Metrics and dashboard ([11](11-metrics.md)) | rework and KPI numbers appear |

Stop after any step if it already gives what you need. Steps 1-4 alone are most of the safety value.

## Prompts to give your agent

Replace the bracketed parts. One prompt per session, review the diff, run its tests.

**Gate.** "Read docs/03-gate-and-hooks.md. Write `gate.py` in Python 3 standard library only, for a repo whose check command is `[cmd]`. Implement `check`, `hook` and the stamp. Output contract: `OK` or failing step plus the last 60 lines. Write tests first, including: a failed check leaves no stamp, a forced push is denied, `check; push` with a failing check is refused, the gate run after the commit stamps the tree that is pushed, a push without a stamp is refused, and with no interpreter available `git push` is refused (exit code 2) while `ls` and `git commit` still run. No network access, no file writes outside the repo and a stamp file, no `eval`, no shell strings built from input."

**Factory.** "Read docs/04-task-factory.md and docs/backlog-format.md. Write `factory.py` with `deps`, `next`, `claim`, `sync`, `ci`, `lint`, `status`. Stdlib only; GitHub access only through the `gh` CLI. Tests use a temporary git repo with a bare remote; cover the double-claim race."

**Budget hook.** "Read docs/06-token-economy.md. Write the PostToolUse and PreToolUse budget hooks reading the session transcript incrementally. Swallow every internal error (a hook must never break a session). Tests for each threshold and for the allowed-tools list past the block."

**Skill.** "Read docs/07 and docs/08, entry [skill]. Write SKILL.md under 5 KB with a description up to 500 characters in third person. First write 3 realistic tasks plus one should-not-trigger prompt and note where you fail without the skill; keep only what fixes those failures."

## Acceptance tests for the whole adoption

1. Break the build on purpose, try to push: refused. Fix, push: allowed.
2. Start two sessions, claim the same row: exactly one succeeds.
3. Push a red commit to `main` in a throwaway repo: an alert issue opens and closes on green.
4. Run a session past 200 calls: tools are denied except git and the harness; a handoff file exists.
5. Add a skill, sync, edit the copy: `sync --check` fails.
6. Grep your repos for your private terms: zero hits in anything you publish.

## Adapting

Replace GitHub Actions or Claude Code only if you re-implement the same verdict lines and hooks. The documents describe behaviour, not tool names, wherever possible; where they name a tool it is because the behaviour depends on it (PreToolUse and PostToolUse hooks, transcript format, `gh api`).

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
