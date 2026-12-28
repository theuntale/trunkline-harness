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
1. Save the work first: commit and push, or say exactly what is not saved. Uncommitted work in a temporary machine is lost.
2. Write one file per task in the project's handoff folder, `handoffs/<task ID>.md` (a short topic name if there is no ID), replacing only that task's previous file, so parallel sessions do not overwrite each other. Never a temporary directory.
3. Put the path in your reply. Facts that outlive the task go to project memory or a doc as well.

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
- The receiving session re-checks branch, PR, CI and files before it trusts a claim.

## Done when
A reader with only this file can run the first next step, and every claim in "State" points at something checkable.

## Stop when
The file is written and its path reported. Do not continue the task afterwards in the same session.
