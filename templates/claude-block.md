<!-- trunkline-standard:begin v1 -->

## Trunkline standard (v1)

- Trunk until release: `git fetch`, `git rebase origin/main`, push to `main` only after the gate printed `OK` on that tree. No merge commits, never force-push.
- Order of one change: tests, code, risk test, changelog, commit, rebase, gate, deliver.
- Risk change (protocol or stored format, settings schema, CI and hooks, dependencies, permissions, architecture decision, public release, more than ~400 changed lines): pin it with a test; after release it goes through a PR labelled `automerge` that merges itself on green CI (the marker label `risk` is added for the digest). This route covers the change to the code; giving access, publishing or deploying still needs a yes (see "Ask before" below).
- Never wait for, poll or subscribe to a PR or a CI run. After a push: one blocking CI-verdict call per pushed sha, two per task at most, then end the session with a short report. A missing run is not a green one.
- Merged PR: its branch is deleted. A session leaves no pushed branch behind, except the branch of an open pull request.
- Commits: Conventional Commits, English, task ID in the scope (`feat(PX-3): ...`). A commit with a task ID ends with the trailers `Task: <ID>` and `Claude-Session: <session link or ID>`; the gate refuses it without them. If your push turned CI red: fix it once, or revert every commit of the try (newest first, one push), now.
- Ask the owner about canon, money, publishing and anything irreversible; a change that waits for that decision is not delivered.
- Ask before any step that cannot be undone or destroys data, gives more access or removes a protection, leaves the project (publish, send, pay, production, also a push that deploys or publishes), or would be a guess. Name the action, the target and how to undo it; a yes covers only that. A refusal by a hook or permission rule is never worked around. A leaked secret: stop pushing, do not repeat its value, report where it is; reverting it is not the fix.
- Local first: checks, lint, search and codegen run as scripts; read tails of logs, never whole logs. CI jobs run sequentially, no matrix fan-out.
- Tokens: one task per thread. Hand off at about 100 model calls (warn at 60, block at 200), hand off in this order: the green slice with a `Partial: <ID>` line, then one handoff file per task in a commit without the task ID in its scope, then pause the row (past the block limit: write the handoff file first, the gate refuses a push without it). Cheap model by default, the expensive one only for design, after two failed tries, or for the blind judge.
- Subagents only to isolate a big read, to get a blind second look, or for parallel work on disjoint paths. They never push.
- Skills are copies of a central skill repository, never edited in a project. A wrong skill is marked, then fixed centrally.
- Whoever starts a task names one to three skills for it; the session loads them before work, or says in one line why none fits.
- Anything longer than a few minutes: one batched job, submit, note how to collect, end; collect in a fresh session.
- The same obstacle a second time: find its cause and fix it, or hand it to a separate task. Do not work around it again.
- End the report with at most three lesson lines; a repeated or costly one becomes a test, rule or skill change.
- A release tag goes on a green main commit and is never moved or deleted.

<!-- trunkline-standard:end -->

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
