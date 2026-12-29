# 10 Security model

## Why this repository has no scripts

Many people refuse to run repositories that ship scripts and hooks, and they are right to: hooks execute on every tool call with the user's rights, and a sync tool writes into every project. A harness is exactly the kind of software that deserves suspicion. So this repository publishes the **specification**, and you (or your agent, under your review) produce the implementation. Nothing here executes. You get the design with none of the supply-chain risk of someone else's code.

Consequences you should keep: read what your agent wrote; run it first in a throwaway repo; keep the standard library as the only dependency; pin everything else by checksum.

## Threats the harness addresses

Each control has a strength. Do not read a weaker one as a guarantee.

| Strength | Means |
|---|---|
| prose | an instruction to the agent; nothing checks it |
| warns | says so and lets it happen |
| detects | notices after the fact |
| blocks | the action fails; a local hook blocks only in sessions that load hooks |
| recovers | undoes it automatically |

| Threat | Control: strength |
|---|---|
| Agent deploys, deletes data, publishes or spends on its own | ask first ([14](14-delegation.md)): prose. The optional [command guard](03-gate-and-hooks.md#guard-for-destructive-commands), for the commands it knows: warns by default, blocks in `on` mode where its hook loads. No credentials for it in the agent's environment: blocks, by the system that holds the resource |
| Agent pushes broken code | push hook with tree stamp: blocks. CI on `main`: detects. Automatic revert, where on, squash-merged PRs only: recovers |
| Agent pushes a secret | scan in the gate: warns by default, blocks a push to `main` in `fail` mode; a pushed branch is only scanned in CI. Scan in CI: detects; a pushed secret is rotated, not just removed. Secret-file deny rules: blocks the usual ways, not a script that opens the file |
| Agent rewrites history | force-push deny: blocks. Main guard alert on a forced push or merge commit: detects |
| Agent weakens tests to go green | test-weakening guard: warns by default, blocks in `fail` mode (override with `Tests-Weakened:`) |
| Runaway sessions burning money | budget reminders: warns. Hard block at 200 calls: blocks. Daily runaway report: detects |
| Agents waiting or polling forever | deny list for watch, long sleep and repeat waits: blocks |
| Prompt injection through PR text, issues, files | fetched content is data: prose. Issues become backlog rows only on the owner's label ([04](04-task-factory.md#intake)): blocks. No untrusted expressions in `run:` and author gating of AI actions, where the workflow checker is on: blocks |
| Supply chain of CI | actions pinned to a commit SHA, checked by the workflow checker: blocks. Tools pinned by version and sha256, no version-bump bot PRs: prose |
| Self-hosted runner compromise | no fork-event jobs, private repos only: prose and repository settings. Read-only permissions and job timeouts, checked: blocks |
| Private data leaking into public artifacts | private-terms scan of the export (list kept outside the repo), export by allowlist, history never published: blocks. In the gate it warns unless set to `fail` |
| Skill drift or tampering | copies verified by `--check` in CI: detects. Deny rules on edits of copies: blocks |
| Telemetry privacy | the usage log writes only counts, names and the fields in [07](07-skills-system.md#usage-tracking), never prompts, code or paths; failure signatures are normalised: by construction of the code you review |

## Independent acceptance

Advice, not something we run. A green CI does not prove the requirement is met: the agent that wrote the code also wrote its tests. For authentication, authorisation, data migrations, infrastructure as code, CI and secret handling, have acceptance checked by someone who did not write the change: the owner, or a fresh session that gets only the requirement and the result, not the author's reasoning. Its verdict is separate from CI and is given before the merge.

## Tokens for automation

Automerge, revert and the queue must start CI after their own pushes, which the default job token cannot do. Give them a GitHub App installation token or a fine-grained personal access token with only the permissions below. Store it as an Actions secret, rotate it, and never expose it to fork pull requests.

| Job | Fine-grained permissions | Repositories |
|---|---|---|
| automerge, branch update, revert PR | Contents and Pull requests: write; Workflows: write if a PR may change workflow files | that one |
| rerun of failed jobs | Actions: write | that one |
| close (marks rows done) | Contents: write; Actions: read | that one |
| alert issues, labels | Issues: write | that one |
| intake, owner digest | Contents and Issues: write | every project |
| nightly sync | Contents and Pull requests: write; Workflows: write for managed workflows | every project |

Keep the per-repository token separate from the central one: the central token reaches every project, so only the central repository holds it. Check the table against the permissions your own API calls report.

## What it does not do

- It does not make agent output correct; it makes wrong code cheap to catch and cheap to undo. A migration, a sent message or deleted data is not code ([14](14-delegation.md#undoing-what-git-does-not-undo)).
- It is not a sandbox. Hooks run with the user's rights; a determined or compromised agent can edit its own settings unless the platform's managed settings protect them. The gate, the hook scripts, the workflows and `skills.txt` are files the agent can commit, so a change to them can switch a guard off: treat it as a risk change and let `verify` in CI flag it, and see [the agent changing its own checks](03-gate-and-hooks.md#when-the-agent-changes-its-own-checks). Use OS-level isolation for untrusted work.
- Hookless sessions (multi-repo cloud threads) skip project hooks and may skip project permission rules; CI re-checks the push rules, so the real gate for code is CI. Commands that never become a commit need a user-level hook or missing credentials.
- Branch protection and rulesets depend on the plan and repository visibility ([03](03-gate-and-hooks.md#when-the-agent-changes-its-own-checks)). Without them the main guard is an after-the-fact alert, not prevention.

## Rules for the public export

- Source of truth stays private. The public repo is built from an allowlist of documents, never from history.
- A private-terms scan (project, channel, device, address and personal names) and a secrets scan run before every export; any hit blocks it.
- Commit author is a no-reply address; no session URLs in public commits.
- Issues and PRs are welcome; accepted changes are re-applied in the private source first, then exported again.

## Review checklist for code your agent wrote

No network calls beyond `gh`; no `eval`/`exec` of fetched text; no shell strings built from input (argument lists only); writes only inside the repo, the stamp and the data folder; advisory and async hooks swallow their own errors and never block on I/O, while the push guard fails closed for a push ([03](03-gate-and-hooks.md#push-hook-rules)); no auto-update; no telemetry sent to third parties (the optional ship step copies counts to a branch of your own repository, nothing else).

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
