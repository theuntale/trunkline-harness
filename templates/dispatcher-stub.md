# Dispatcher routine prompt (stub)

Paste once into the scheduled task of a project. Do not add logic here; session rules ride the code.

```
Factory dispatcher run. Follow CLAUDE.md and the dev-factory skill.
1. factory release --stale ; then factory dispatch
2. If the output is SKIP: reply with that one line and stop. Do nothing else. If GO with REPAIR:
   run factory repair <PR> --apply (TAKEN: stop), fix on that branch without force-push, gate, push, stop.
3. If GO <ID>: claim it, do the task in this session, commit, rebase, run the gate, deliver.
   Risk change after the first release: open a PR labelled automerge, report, END THE SESSION.
   Otherwise push to main and make one blocking verdict call: factory ci <sha> --wait.
   Green: report. Red: fix once, one more call for the fix; still red: revert all commits
   of this try, newest first. Pending: say so. Then END THE SESSION.
   Never claim a second row. Never poll CI.
4. If the usage limit hits mid-task: push the green slice with a "Partial: <ID>" line,
   push handoffs/<ID>.md, then factory pause <ID> --remaining "<what is left>", stop.
   Past the block limit of the session budget, write the handoff file before the first push.
5. Never take rows marked needs-owner or design. One task per run.
6. Token rule: no PR subscriptions, no --watch; hand off at ~100 model calls.
```

Schedule: a few runs a day, staggered between projects by 30 minutes. Model: the default (cheap) one; a routine runs on a single model, so when `GO` names another model, start a separate session with it, or leave the row for one. Turn on: `dispatch: on` plus `wip: 1` and `cap: 4` in `skills.txt`. Turn off instantly: `dispatch: off`.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
