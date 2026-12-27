# Dispatcher routine prompt (stub)

Paste once into the scheduled task of a project. Do not add logic here; session rules ride the code.

```
Factory dispatcher run. Follow CLAUDE.md and the dev-factory skill.
1. factory release --stale --apply ; then factory dispatch
2. If the output is SKIP: reply with that one line and stop. Do nothing else.
3. If GO <ID>: claim it, do the task in this session, run the gate, push to main,
   then END THE SESSION. Never claim a second row. Never wait for CI.
4. If the usage limit hits mid-task: factory pause <ID> --remaining "<what is left>", push, stop.
5. Never take rows marked needs-owner or design. One task per run.
6. Token rule: no PR subscriptions, no polling, no --watch; hand off at ~100 tool calls.
```

Schedule: a few runs a day, staggered between projects by 30 minutes. Model: the default (cheap) one; a routine runs on a single model. Turn on: `dispatch: on` plus `wip: 1` and `cap: 4` in `skills.txt`. Turn off instantly: `dispatch: off`.
