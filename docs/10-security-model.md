# 10 Security model

## Why this repository has no scripts

Many people refuse to run repositories that ship scripts and hooks, and they are right to: hooks execute on every tool call with the user's rights, and a sync tool writes into every project. A harness is exactly the kind of software that deserves suspicion. So this repository publishes the **specification**, and you (or your agent, under your review) produce the implementation. Nothing here executes. You get the design with none of the supply-chain risk of someone else's code.

Consequences you should keep: read what your agent wrote; run it first in a throwaway repo; keep the standard library as the only dependency; pin everything else by checksum.

## Threats the harness addresses

| Threat | Mitigation |
|---|---|
| Agent pushes broken code or secrets | gate + push hook with tree stamp, secrets scan before the push and again in CI, secret-file deny rules; a pushed secret is rotated, not just removed |
| Agent rewrites history | force-push deny, main guard opens an alert on a forced push or merge commit |
| Agent weakens tests to go green | test-weakening guard, `Tests-Weakened:` needed to override |
| Runaway sessions burning money | call and context budget, hard block at 200, daily report of runaways |
| Agents waiting or polling forever | deny list for watch, long sleep and repeat waits |
| Prompt injection through PR text, issues, files | agents treat fetched content as data; issues become backlog rows only on the owner's label ([04](04-task-factory.md#intake)); workflows never put untrusted expressions in `run:`; AI actions gate on author association; fork events never reach self-hosted runners |
| Supply chain of CI | third-party actions pinned to a commit SHA; downloaded tools pinned by version and sha256; no version-bump bot PRs |
| Self-hosted runner compromise | no fork-event jobs, private repos only, no write permissions by default, job timeouts |
| Private data leaking into public artifacts | private-terms scan (list kept outside the repo), history never published, export by allowlist |
| Skill drift or tampering | skills synced from one place, copies verified by `--check`, edits to copies denied |
| Telemetry privacy | usage log holds counts, names and the fields listed in [07](07-skills-system.md#usage-tracking), never prompts, code or paths; failure signatures are normalised (strings, secrets, URLs, paths, hashes, numbers stripped) |

## Tokens for automation

Automerge, revert and the queue must start CI after their own pushes, which the default job token cannot do. Give them a GitHub App installation token or a fine-grained personal access token with only the permissions below. Store it as an Actions secret, rotate it, and never expose it to fork pull requests.

| Job | Fine-grained permissions | Repositories |
|---|---|---|
| automerge, branch update, revert PR | Contents and Pull requests: write; Workflows: write if a PR may change workflow files | that one |
| rerun of failed jobs | Actions: write | that one |
| alert issues, labels | Issues: write | that one |
| intake, owner digest | Contents and Issues: write | every project |
| nightly sync | Contents and Pull requests: write; Workflows: write for managed workflows | every project |

Keep the per-repository token separate from the central one: the central token reaches every project, so only the central repository holds it. Check the table against the permissions your own API calls report.

## What it does not do

- It does not make agent output correct; it makes wrong output cheap to catch and cheap to undo.
- It is not a sandbox. Hooks run with the user's rights; a determined or compromised agent can edit its own settings unless the platform's managed settings protect them. The gate, the hook scripts, the workflows and `skills.txt` are files the agent can commit, so a change to them can switch a guard off: treat it as a risk change and let `verify` in CI flag it. Use OS-level isolation for untrusted work.
- Hookless sessions (multi-repo cloud threads) skip local hooks; CI re-checks the rules, so the real gate is CI.
- Branch protection may be unavailable on a plan; the main guard is an after-the-fact alert, not prevention.

## Rules for the public export

- Source of truth stays private. The public repo is built from an allowlist of documents, never from history.
- A private-terms scan (project, channel, device, address and personal names) and a secrets scan run before every export; any hit blocks it.
- Commit author is a no-reply address; no session URLs in public commits.
- Issues and PRs are welcome; accepted changes are re-applied in the private source first, then exported again.

## Review checklist for code your agent wrote

No network calls beyond `gh`; no `eval`/`exec` of fetched text; no shell strings built from input (argument lists only); writes only inside the repo, the stamp and the data folder; advisory and async hooks swallow their own errors and never block on I/O, while the push guard fails closed for a push ([03](03-gate-and-hooks.md#push-hook-rules)); no auto-update; no telemetry sent to third parties (the optional ship step copies counts to a branch of your own repository, nothing else).

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
