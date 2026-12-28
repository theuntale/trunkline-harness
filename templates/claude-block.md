<!-- trunkline-standard:begin v1 -->

## Trunkline standard (v1)

- Trunk until release: `git fetch`, `git rebase origin/main`, push to `main` only after the gate printed `OK` on that tree. No merge commits, never force-push.
- Risk change (protocol or save format, settings schema, CI, dependencies, architecture decision, more than ~400 changed lines): pin it with a test; after release it goes through a PR labelled `automerge` that merges itself on green CI (the marker label `risk` is added for the digest).
- Never wait for, poll or subscribe to a PR or a CI run. After a push: at most one blocking CI-verdict call, then end the session with a short report.
- Merged PR: its branch is deleted. A session leaves no pushed branch behind.
- Commits: Conventional Commits, English, task ID in the scope (`feat(PX-3): ...`). If your push turned CI red: fix it once, or revert your own commit, now.
- Ask the owner about canon, money, publishing and anything irreversible.
- Local first: checks, lint, search and codegen run as scripts; read tails of logs, never whole logs. CI jobs run sequentially, no matrix fan-out.
- Tokens: one task per thread. Hand off at about 100 tool calls (warn at 60, block at 200). Cheap model by default, the expensive one only for design or after two failed tries.
- Subagents only to isolate a big read, to get a blind second look, or for parallel work on disjoint paths. They never push.
- Skills are copies of a central skill repository, never edited in a project. A wrong skill is marked, then fixed centrally.
- Whoever starts a task names one to three skills for it; the session loads them before work, or says in one line why none fits.
- Anything longer than a few minutes: one batched job, submit, note how to collect, end; collect in a fresh session.
- The same obstacle a second time: find its cause and fix it, or hand it to a separate task. Do not work around it again.
- End the report with at most three lesson lines; a repeated or costly one becomes a test, rule or skill change.
- A release tag goes on a green main commit and is never moved or deleted.

<!-- trunkline-standard:end -->

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
