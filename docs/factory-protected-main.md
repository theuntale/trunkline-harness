# The task factory when `main` is protected

**Status: built and tested against a local Git server that refuses pushes to `main`. Not yet run on a hosted repository with required reviews, or with a team.**

The [core factory](04-task-factory.md) takes a task by pushing a one-line claim commit to `main`. Where `main` requires a pull request, that push is refused. This option, for [use in a business](13-enterprise-profile.md), keeps the claims on a separate branch. It is off by default. Give this page to your coding agent as the specification.

## Behaviour

**Switch.** One setting names the claims branch, for example `factory-state`. Without it the factory behaves as before. `main` is not accepted as a name.

**State.** An orphan branch holds one file per task, `claims/<ID>.json`, with five fields: the task ID, the status the backlog row on `main` showed when the record was written, the current status, the `main` commit the claim started from, and the head of `main` when the record was written.

**Lock.** To change a status: fetch the branch, apply the records to the backlog, decide, commit the new record on top of the branch tip, push without force. A rejected push means another writer was first: fetch and decide again, up to a fixed number of tries. Each commit carries a random line, so two writers never build the same commit.

**Reading.** Every command that reads the queue applies the records first. A record counts only while the row on `main` still shows the recorded status and has shown no other since it was written; a merged change to the row wins, also when a later change puts the old status back. A clone that cannot read that history cannot tell. If the branch cannot be fetched, reading warns and claiming fails.

**Task work.** The agent works on a branch and opens a pull request with the task ID in the title. A person approves and merges. The agent never pushes to `main`, never approves its own work.

**Closing.** A job that runs after green CI on `main` marks the row done on the claims branch. It refuses a commit that is not on `main`, a reverted change and a paused task without an explicit statement that it is finished.

**Bookkeeping.** Moving finished rows to the archive and folding changelog notes changes files on `main`, so the command only edits the working copy; commit it in any pull request. Until then `main` shows a finished row as open and the claims branch says done.

**Issues into tasks.** If you feed the backlog from issues, open a pull request per new row instead of writing to `main`.

## Acceptance tests to ask for

1. Against a local bare repository whose server hook refuses pushes to `main`: claim, release, pause, close leave `main` untouched.
2. Two sessions claim the same task, including the case where both pass the check before either pushes: exactly one succeeds.
3. A row does not close before its pull request is merged, or on red CI, or after a revert.
4. With the switch off, every write goes where it went before.

## What your administrator has to allow

- The automation identity can push the claims branch. Rules that cover all branches must exclude it.
- On the claims branch, block force pushes and deletion, nothing else.
- Protected branches and rulesets are free for public repositories; private ones need a paid GitHub plan (Checked: 2026-12, [about protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)).

## Limits

- The lock is cooperative. Anyone who can push the claims branch can change a status, and a false "done" unblocks dependent tasks. It cannot put code on `main`.
- The branch history is a record of who did what, not a tamper-proof audit log.
- An automatic revert is also a pull request and waits for its approval. Decide who gives it at night.

## Why a separate branch

| Way | Claim race | Audit | GitHub Free | What an administrator accepts |
|---|---|---|---|---|
| Claims branch (chosen) | the push is the lock | branch history | works wherever `main` can be protected | one unprotected branch that holds no code |
| Bypass for an app | the push is the lock | history of `main` | public repositories and paid plans only | an identity that can write anything to `main` |
| Status through pull requests | not a lock: two open requests both look free | pull requests | works | every claim waits for checks and an approval |

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
