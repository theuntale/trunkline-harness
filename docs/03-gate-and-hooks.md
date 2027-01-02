# 03 The gate and hooks (behaviour spec)

This is a specification. Your agent writes the implementation for your language and stack. Python 3 standard library is a good fit: it runs everywhere an agent runs, needs no installs and has no supply chain.

## Gate

One entry point, `gate check`:

- Runs the project's check (`check:` lines in `.claude/skills.txt`; the first whose program is on `PATH`, run as an argument list without a shell; none means fail). The command covers lint, types, tests and format.
- Runs the harness' own mechanical checks (below) as steps.
- Output contract: stdout is exactly `OK` on success (warnings and notes go to stderr); otherwise the failing command with its exit code and the path of the full log, then up to 25 distinct lines that look like errors, then the **last 15 lines**, each cut at 300 characters. An error far above the end stays visible and a long log stays cheap. Exit code non-zero on failure.
- Records a stamp for the commit that passed: the hash of the committed content tree (`git rev-parse HEAD^{tree}`, so it does not change when only a commit message or commit id changes), plus the patch-id of the change against `origin/main`. A rebase onto a newer `origin/main` does change the content tree; the patch-id is what recognises the same change after that rebase. `check` deletes the old stamp first, so a failed check leaves no stamp, and so does a dirty working tree: if `git status --porcelain` is not empty, before or after the check, `check` fails (ignore generated files in `.gitignore`), because the check would test files that the push does not carry. The gate therefore runs **after** the commit (and after the rebase), on exactly what will be pushed; a change of the tree (an amend or a new commit with other content) invalidates the stamp; a message-only amend keeps it, and the push hook checks the message again ([defaults](#defaults-the-hook-needs)).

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
| commit subjects | Conventional Commits, types `feat fix refactor perf test docs build ci chore`, for the commits ahead of origin (so the commit exists before the gate runs); merge and `Revert "..."` subjects are skipped |
| commit trailers | a commit with a task ID in its scope (such as `PX-3` or `T1.3`) needs `Task:` and `Claude-Session:` trailers (fail); a `feat`, `fix`, `refactor` or `perf` commit that changes code without an ID warns |
| one task per session | `claim` notes the session id and task ID in a file under `.git/`; a later commit of that session with another ID fails. A claim of several rows at once lets the session commit under any of them; releasing one of them drops the whole record |
| claim present | a task ID with no claim commit on `origin/main` or `HEAD` warns |
| secrets scan | keys and tokens in the added lines of the commits ahead of origin; mode `secret-scan: warn\|fail\|off`, default `warn`; a scan in CI after the push only detects, so a secret that got pushed must be rotated |
| risk without a test | a CI or risk-glob change without a test file or a `Pin-Waived: <reason>` trailer; mode `risk-pin: warn\|fail\|off` |
| test-weakening guard | flags deleted test files and functions, fewer assertion lines, new skip/xfail/todo markers, trivial assertions; override with a `Tests-Weakened: <reason>` trailer, for a test that is really obsolete (nothing checks the reason); mode `warn` default |
| workflow check | CI standard rules W1..W16 where `ci-standard: v1` |
| agents check | agent file front matter rules where `agents-check: v1` |
| quality ratchet | size (file over 2 MB, total over 80 MB) and complexity (over 15) may not grow versus a baseline file |
| private-terms | configured words must not appear in tracked files; list comes from an env var or a file outside the repo |
| red-main | refuse while the alert issue is open unless `Fixes-red:` trailer; the issue has the label `alert` and a title starting `main is red:`; if it cannot be read (offline), let the push through |
| budget report | prints `BUDGET:`/`HANDOFF:` lines; at the block limit refuses until the task's handoff file exists |

Start with the project check and the stamp; then add the other steps one at a time, each new one as a warning until it has run clean (subjects and trailers are small enough to fail from the start).

**`risk`** is the mechanical part of the [risk list](02-workflow.md#risk-changes). It says yes for: CI files (`.github/`), dependency manifests and lock files, decision records (`adr/`, `decisions/`), any `risk:` glob of the project, or more than 400 changed lines outside tests, data and docs. `risk-label` adds the label when it says yes. **`verify`** re-runs in CI what needs no local state: forced push, commit subjects and trailers, secret-like files, and harness files changed by anything but a sync commit.

### Push hook rules

`PreToolUse` on the shell tool denies:

- `git push` to `main` unless a stamp already exists for the tree being pushed, or the same patch cleanly rebased onto a newer origin (same patch-id; see [rebase after the check](#rebase-after-the-check)). The hook runs **before** the shell command, so it can only see a stamp written by an earlier call: the order is commit, rebase, `gate check` (its own call), then push;
- any force push, and bypasses (`--no-verify`, `commit -n`, `core.hooksPath`);
- moving or deleting a release tag (`vX.Y.Z`);
- reading or writing secret files (`.env`, key files, credentials);
- waiting: `gh pr checks --watch`, `gh run watch`, `sleep` of 30 seconds or more, a second blocking CI-verdict call for the same sha, and a third in one session ([04](04-task-factory.md#ci-verdict)).

This list does not cover deployment, data or infrastructure deletion, or publishing: [14](14-delegation.md#the-table) says what holds those, and the optional [guard](#guard-for-destructive-commands) covers part of it. A refused call is reported and asked about, never [reached another way](14-delegation.md#a-step-is-refused).

Chaining `gate check && git push` in one call is only a convenience, and it works only if your hook is written to accept that exact chain: the whole command is `python3 .claude/trunkline/gate.py check` (your gate's path), `&&`, one `git push`, with nothing before, between or after (the shell then stops before the push when the check fails). Never `;` or a pipe: they push after a failed check. A hook that merely looks for a stamp refuses the chained form the first time, because the stamp does not exist yet when the hook runs. Test both forms. A second layer is a native `git pre-push` hook that applies the push rules for `main` where session hooks do not load; ours is installed by `check` and `claim` and only warns by default (`push-guard: warn\|on\|off`). It must let through a commit that meets one of the [contracts for commits that skip CI](04-task-factory.md#commits-that-skip-ci), because `claim` pushes before any check. A push that changes only synced files (the skill copies and managed files) needs no stamp.

### Defaults the hook needs

Decide these once and test each.

| Point | Default |
|---|---|
| Input and output | JSON on stdin with `tool_name` and `tool_input` (`command` for the shell tool, `file_path` for file tools). Exit 0 with no output allows; exit 2 with the reason on stderr denies |
| Push to `main` | a `git push` whose destination is `main` (`main`, `refs/heads/main`, `+main`, `:main`, `HEAD` while on `main`), one with no refspec while on `main`, `--all` or `--mirror`. A command with `git` and `push` that you cannot parse, or one that uses `git -C`, `--git-dir` or `--work-tree`, counts too. The stamp is compared with the tree of the source ref |
| Nested commands | split on `&&`, `\|\|`, `;`, `\|`, `&` and newlines, and treat quotes, backticks and `$(` as separators, so `bash -c "git push"` is seen; also read the command once with quotes simply removed, so `git push origin "main"` is seen, and apply both readings. String matching is not a sandbox: a push inside a script is invisible, and CI is the backstop |
| Patch-id | `git diff $(git merge-base HEAD origin/main) HEAD \| git patch-id --verbatim`, first field (without `--verbatim` a whitespace-only edit keeps the old id). No `origin/main` or an empty diff gives an empty id, which never matches |
| Stamp | a file at `git rev-parse --git-path gate-stamp` (per worktree, never tracked): tree hash, patch-id, `HEAD` sha, the `origin/main` sha at check time |
| Reword after the check | the tree stamp survives, so the hook runs the trailer checks again at push time (the subject rule runs at `check` and in CI) |
| Secret files | `.env` and `.env.*` (not `.example` or `.sample`), `*.pem`, `*.key`, private SSH keys, `client_secret*.json`, `token.json`, files under `config/` with `secret` or `token` in the name; the project extends the list |

**A guard hook must fail closed for the dangerous action.** In Claude Code a hook blocks a call only with exit code 2 (exit 1 is a non-blocking error); by default any other failure (the interpreter is missing, a crash, a timeout) is a non-blocking error and the call goes through. So the push hook command must test for its interpreter (by running it, `python3 -c ''`) and for its script file first: with both, it runs the checks; otherwise it refuses `git push` (exit code 2 and a reason on stderr) and lets every other command run, so a broken machine can still commit. The script test matters because `python3 missing.py` also exits 2, which reads as a deliberate deny of every matched command. For the refusal branch use only shell built-ins (a `while read` loop over stdin and `case` to spot `git` and `push`), so it does not depend on `cat` or `grep`. Claude Code 2.1.295 and later also accepts `"onFailure": "block"` on a hook, which turns a timeout or crash into a deny; it denies every matched command, not just pushes, so add it only if you accept that (checked 2026-12, hooks reference). Test: without the interpreter, and without the script, a push is refused while `ls` and `git commit` run.

### When the agent changes its own checks

The gate, hook scripts, check configuration and workflows are files the agent can commit, so a green result may come from a check it has just weakened. We run only a warning: the merge job, taken from `main`, labels a pull request that edits its own checks; a direct push gets no label (where [`verify`](#gate) runs, CI fails afterwards on changed hook scripts or settings). The rest is a recommendation. For a change that touches them:

- run the check from the version on `main` (a second checkout of `main`; its scripts read the changed tree as data and never execute the change's code with a write token);
- take the workflow that does this from the default branch too: a workflow edited in a pull request can otherwise skip the step. GitHub's `pull_request_target` reads the workflow from the default branch, but running the pull request's code under it hands that code your secrets ([GitHub docs](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target), checked 2026-12);
- give the agent's token no permission to change workflow files, or let the owner merge such changes;
- where the plan allows, add a [ruleset](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) on `main` with required status checks. Rulesets work in public repositories on GitHub Free; private repositories need Pro, Team or Enterprise Cloud (checked 2026-12). A required check proves only that a check of that name passed, so it does not replace the points above.

### Rebase after the check

The same patch-id says that your change is the same, not that it behaves the same on a new base: someone may have changed a function you call. Recommendation: accept the patch-id only when everything that arrived with the new base is backlog or changelog files (`git diff --name-only <base at check> origin/main`, so the stamp records that base); otherwise run the gate again. Ours is looser: it accepts the same patch-id on any newer base, warns when other files arrived with it (it can be set to refuse) and leaves the combination to CI.

## Session hooks

| Hook | Event | Does | Blocking? |
|---|---|---|---|
| budget | `PostToolUse` | counts model calls and context size from the transcript increment; at 60 calls or 200k context adds a reminder to the model and a message to the user; at 100 calls or 266k says hand off now; repeats every 40 calls | never |
| budget gate | `PreToolUse` | from 200 calls denies every tool except `git` and the harness scripts, tells the model to write a handoff and end; the handoff file must stay writable, or the push check that asks for it can never pass: ours allows Read, Write and Edit of `handoffs/<name>.md` in the repository root or the project folder and nothing else (a harness subcommand also works); subagents are not blocked | yes |
| stuck signal | `PostToolUse`, `PostToolUseFailure` | a pure counter over results (see below); warns the model, never blocks | warn only |
| usage log | `PostToolUse` (Skill), `UserPromptExpansion`, failures, `SessionEnd` | appends skill events to a local JSONL; never prompts, arguments, output or paths | async |
| token summary | `Stop` | writes one small JSON per session with counts only | async |
| ship | `SessionEnd` | copies new events to a dedicated data branch | async |

### Stuck-agent signal

Two rules over the results of one session: `same` (the last 3 failures have the same fingerprint) and `many` (6 red results in a row that are not all equal: each fix opens a new error, or two errors take turns). A passing check is the only reset; a parallel batch counts as one result and a "confirmation needed" answer is neutral. The fingerprint is a hash of the sorted failing lines (test names, exceptions, linter findings) without folders, numbers and hashes, so the same failure on another machine is the same failure. The message tells the model to stop and check its own explanation before the next attempt. Cloud sessions have no hooks, so the gate prints the same note.

It stays a **warning**. Measured on 61 signals, labelled from their content by a model (Claude), not by a person, on the same logs the counting was tuned on: of the 57 with a clear label, precision 0.47 overall, 0.71 for `same`, 0.30 for `many`. Raising the thresholds only dropped real signals, so the gain came from changing what is counted. A rule may become a block only when at least 90 % of at least 30 labelled reports were real.

Hooks load only when the session starts **inside** the project. A multi-repo cloud session has none, so CI re-checks the hook rules (`verify`) and is the real gate there.

## Guard for destructive commands

A second `PreToolUse` check on the shell tool, for commands that destroy something or leave the project. It is a safety net against mistakes, **not a security boundary**.

| With `destructive-guard: on` | Commands |
|---|---|
| refused | force push (`--force-with-lease` passes), `git reset --hard`, `git clean -fd`, recursive `rm` of a filesystem root, home or system directory, `terraform destroy`, deleting a GitHub repository |
| asks the person; **refused in a cloud session**, where a prompt would stall an unattended thread | `kubectl delete` (passes with an explicit local test `--context`), `DROP` and `TRUNCATE` sent through a database client (local and test databases pass), publishing a package, creating a published GitHub release or deleting a release |

- **Modes:** `destructive-guard: off|warn|on`, default `warn`: the command **runs** and the agent is told. `destructive-allow: <rule>, ...` drops single rules for a project. The refusal tells the agent not to rewrite the command, and to hand it to the owner instead.
- **What gets past it:** it reads the command text. A script file, a command held in a variable, an MCP tool or the PowerShell tool is not seen. `rm -rf` of a project folder is not a root and runs.
- **It fails open:** an error inside the guard lets the command run. The push hook above does the opposite for a push.
- **Cloud sessions:** permission rules and hooks in a repository's settings may not apply there (in our cloud threads with several repositories they did not). Put the guard into user-level settings from the environment's setup script, and test in your own environment that it fires (checked 2026-12, our sessions only). CI cannot replace it: a deleted cluster is not a commit.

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
