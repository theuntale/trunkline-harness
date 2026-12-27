# 03 The gate and hooks (behaviour spec)

This is a specification. Your agent writes the implementation for your language and stack. Python 3 standard library is a good fit: it runs everywhere an agent runs, needs no installs and has no supply chain.

## Gate

One entry point, `gate check`:

- Runs the project's check (`check:` lines in `skills.txt`, first runnable one wins; lint, types, tests, format).
- Runs the harness' own mechanical checks (below) as steps.
- Output contract: exactly `OK` on success; otherwise the failing step names and the **last 60 lines** of its output plus a log path. Exit code non-zero on failure.
- Records a stamp for the commit that passed: the hash of the committed content tree (`git rev-parse HEAD^{tree}`, so it does not change when only a commit message or commit id changes), plus the patch-id of the change against `origin/main`. A rebase onto a newer `origin/main` does change the content tree; the patch-id is what recognises the same change after that rebase. A failed check leaves no stamp. The gate therefore runs **after** the commit (and after the rebase), on exactly what will be pushed; amending or committing again invalidates the stamp.

Subcommands worth having:

| Command | Purpose |
|---|---|
| `check` | the above |
| `hook` | Claude Code `PreToolUse` hook, JSON on stdin |
| `verify <range>` | re-check hook rules server-side for hookless sessions (runs in CI) |
| `risk [base]` | prints `RISK: none` or `RISK: yes (<kinds>)` from paths and size only |
| `risk-label <pr> <base>` | CI step: label a PR `risk` |

### Steps the gate runs

| Step | Rule |
|---|---|
| backlog lint | every open `auto` row has acceptance naming a test, a command or a PASS verdict; backlog format check where `backlog-format: v1` |
| commit subjects | Conventional Commits for the commits ahead of origin (so the commit exists before the gate runs) |
| commit trailers | task ID in scope; `Task:` trailer; code commits carry an ID |
| one task per session | a second task commit in a claimed session fails |
| claim present | task commits without a claim warn |
| test-weakening guard | flags deleted test files and functions, fewer assertion lines, new skip/xfail/todo markers, trivial assertions; override with a `Tests-Weakened: <reason>` trailer; mode `warn` default |
| workflow check | CI standard rules W1..W14 where `ci-standard: v1` |
| agents check | agent file front matter rules where `agents-check: v1` |
| quality ratchet | size (file over 2 MB, total over 80 MB) and complexity (over 15) may not grow versus a baseline file |
| private-terms | configured words must not appear in tracked files; list comes from an env var or a file outside the repo |
| red-main | refuse while the alert issue is open unless `Fixes-red:` trailer |
| budget report | prints `BUDGET:`/`HANDOFF:` lines; at the block limit refuses until the handoff file exists |

### Push hook rules

`PreToolUse` on the shell tool denies:

- `git push` to `main` unless a stamp already exists for the tree being pushed, or the same patch cleanly rebased onto a newer origin (same patch-id; CI checks the combination). The hook runs **before** the shell command, so it can only see a stamp written by an earlier call: the order is commit, rebase, `gate check` (its own call), then push;
- any force push, and `--no-verify` style bypasses;
- moving or deleting a release tag;
- reading or writing secret files (`.env`, key files, credentials);
- waiting: `gh pr checks --watch`, `gh run watch`, `sleep` of 30 seconds or more, a second blocking CI-verdict call in the same session.

Chaining `gate check && git push` in one call is only a convenience, and it works only if your hook is written to accept that exact chain (the shell then stops before the push when the check fails). Never `;` or a pipe: they push after a failed check. A hook that merely looks for a stamp refuses the chained form the first time, because the stamp does not exist yet when the hook runs. Test both forms. An optional second layer is a native `git pre-push` hook that applies the same stamp rule.

**A guard hook must fail closed for the dangerous action.** In Claude Code a hook blocks a call only with exit code 2 (exit 1 is a non-blocking error); any other failure (the interpreter is missing, a crash, a timeout) is a non-blocking error and the call goes through. So the push hook command must test for its interpreter first: with it, it runs the checks as usual; without it, it refuses `git push` (exit code 2 and a reason on stderr) and lets every other command run, so a machine without the interpreter can still commit. Do not make every hook failure block everything: that locks the whole session out. Test both paths: no interpreter plus push is refused, no interpreter plus `ls` or `git commit` runs.

## Session hooks

| Hook | Event | Does | Blocking? |
|---|---|---|---|
| budget | `PostToolUse` | counts model calls and context size from the transcript increment; at 60 calls or 120k context adds a reminder to the model and a message to the user; at 100 calls or 160k says hand off now; repeats every 40 calls | never |
| budget gate | `PreToolUse` | from 200 calls denies every tool except `git` and the harness scripts, tells the model to write a handoff and end; the handoff is written through a harness subcommand (for example `gate handoff`) or by allowing writes to that one file; subagents are not blocked | yes |
| stuck signal | `PostToolUse`, `PostToolUseFailure` | a pure counter over results (see below); warns the model, never blocks | warn only |
| usage log | `PostToolUse` (Skill), `UserPromptExpansion`, failures, `SessionEnd` | appends skill events to a local JSONL; never prompts, arguments, output or paths | async |
| token summary | `Stop` | writes one small JSON per session with counts only | async |
| ship | `SessionEnd` | copies new events to a dedicated data branch | async |

### Stuck-agent signal

Two rules over the results of one session: `same` (the last 3 failures have the same fingerprint) and `many` (6 red results in a row that are not all equal: each fix opens a new error, or two errors take turns). A passing check is the only reset; a parallel batch counts as one result and a "confirmation needed" answer is neutral. The fingerprint is a hash of the sorted failing lines (test names, exceptions, linter findings) without folders, numbers and hashes, so the same failure on another machine is the same failure. The message tells the model to stop and check its own explanation before the next attempt. Cloud sessions have no hooks, so the gate prints the same note.

It stays a **warning**. Measured on 61 signals labelled by hand from the content: precision 0.47 overall, 0.71 for `same`, 0.30 for `many`. Raising the thresholds only dropped real signals, so the gain came from changing what is counted. A rule may become a block only when at least 90 % of at least 30 labelled reports were real.

Hooks load only when the session starts **inside** the project. A multi-repo cloud session has none, so CI re-checks the hook rules (`verify`) and is the real gate there.

## Settings written by sync

- `permissions.deny`: force pushes, tag moves and deletes, secret files, direct edits of synced paths.
- The hooks above.
- `env.CLAUDE_CODE_SUBAGENT_MODEL=sonnet`, `model: sonnet` default, `outputStyle: Concise`.
- Other keys the project already has are kept.

## Other mechanical checks

- **Main guard** (CI on push): a forced push to the default branch, or a push that brings a merge commit, opens an issue labelled `alert` and `needs-owner`. This substitutes for branch protection on plans that lack it.
- **Rules registry**: a table listing every rule of the standard, where it is enforced and the kind (`hook`, `code`, `CI`, `test`, `prose` with an `accepted:` reason, `todo`). A test checks that every bullet of the managed block has a row and every named file or test exists. Prose rules are allowed, but visible.
- **Contracts test**: a new gate or CI rule is run against all projects in advisory mode before it may fail; the central repo's CI does that.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
