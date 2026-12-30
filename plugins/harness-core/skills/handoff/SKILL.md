---
name: handoff
description: "Write a handoff file so a fresh session continues the work without the chat history. Use at a token or call budget warning, before clearing the context, when passing a task to another session, or when asked to hand off. Not for a lesson from the session (session-retro)."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/trunkline-harness"
---

# Handoff

The next session has none of your context and may run on another machine. Write what it needs to act, nothing else.

## Steps
Past the block limit of the session budget, write the handoff file first, then run the gate and push: the gate refuses a push without it. Then go on in the order below, skipping what is done.

1. Save the work first: commit and push, or say exactly what is not saved. Uncommitted work in a temporary machine is lost. Backlog task: add a `Partial: <task ID>` line to that commit (and to its pull request body), so a green CI does not close the row.
2. Write one file per task in the project's handoff folder, `handoffs/<task ID>.md` (a short topic name if there is no ID), replacing only that task's previous file, so parallel sessions do not overwrite each other. Never a temporary directory.
3. Commit the file and push it through the gate, like any change: to the branch of the open pull request if there is one, else to the default branch (where that branch takes only pull requests, to your task branch). Leave the task ID out of the commit scope, so a close job does not count it as delivered work. A file that is only in the working tree is lost with a temporary machine. If the push is refused, put the whole handoff in your reply. Backlog task: only now pause the row. The order is slice, handoff, pause, because the pause frees the row.
4. Put the path and the branch in your reply. Facts that outlive the task go to project memory or a doc as well.

## Content (about 60 lines, link instead of copying)
```
# Handoff: <topic>
Written: <date, time, time zone>. True at that time; verify before acting.
## Goal
<one sentence: what the owner actually wants>
## State
Done / in progress / not started. Branch, PR, commit, job IDs, files touched.
## Decisions
<what was decided and rejected, with the reason>
## Dead ends
<what was tried and why it failed>
## Next steps
1. <first action, exact command or file>
## Open questions
<what needs the owner, with a recommended answer>
## Read first
<paths and links>
```

## Rules
- Separate facts from guesses; mark guesses `assumption:`.
- Keep decisions, open bugs, exact commands and paths. Drop logs, diffs and the story of the session.
- No secrets or personal data: "key in variable X", never the value.
- A lasting prohibition ("never do X") also goes into the instruction file every session loads. Summaries lose "do not" lines.
- The receiving session fetches, reads the file from the named branch in its own checkout (branch gone with a merged pull request: read the default branch; gone without one: the work was not handed over, say so and do not go on from an older state), and re-checks branch, PR, CI and files before it trusts a claim.

## Done when
A reader with only this file can run the first next step, and every claim in "State" points at something checkable.

## Stop when
The file is pushed and its path and branch reported. Do not continue the task afterwards in the same session.
