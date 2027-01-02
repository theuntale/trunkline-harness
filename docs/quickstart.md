# Quickstart: your first refused push

The smallest proof that the harness idea works for you: a push that a failing check stops. It uses a throwaway repository and a local remote, so nothing you own can break. It builds only the gate and its push hook. For an existing repository, continue with [Try it on an existing repository](../README.md#try-it-on-an-existing-repository).

In one trial on Linux the agent wrote the gate in about 2 minutes, about 270 lines that you then have to read. We have not timed the whole path, and nobody outside the project has reported running it yet.

**You need:** Git, Python 3 available as `python3`, and a coding agent that supports hooks before a shell command (written for Claude Code). There is no code to download: your agent writes the gate, and you read it before it runs.

## 1. A throwaway repository with a remote

In your own terminal, in an empty folder:

```
git init --bare -b main remote.git
git clone remote.git sandbox
cd sandbox
```

Add four things:

- `test_sample.py`, a test that passes: a `unittest.TestCase` with one assertion;
- `.claude/skills.txt` with the line `check: python3 -m unittest -q`;
- `.gitignore` with `__pycache__/`;
- a copy of [03 The gate and hooks](03-gate-and-hooks.md), saved as `gate-spec.md`.

Then commit and push the first commit yourself. No hook applies to your own terminal.

```
git add -A
git commit -m "chore: start"
git push origin HEAD:main
```

Expected: the push succeeds.

## 2. Let your agent write the gate

Start the agent in `sandbox` and give it this prompt:

> Read gate-spec.md. Write `tools/gate.py` in Python 3, standard library only, with two subcommands. `check` runs the `check:` line of .claude/skills.txt on a clean tree and, when it passes, stamps the committed tree; otherwise it prints the failure. `hook` is a Claude Code PreToolUse hook that refuses `git push` to `main` without a stamp for the tree being pushed. Register the hook in .claude/settings.json so that a missing interpreter or script refuses `git push` with exit code 2 and lets other commands run. Write tests for: a failed check leaves no stamp, a dirty tree fails, a push without a stamp is refused. Do not add the other steps yet. No network, no `eval`, no shell strings built from input.

Read the script and the settings change before you accept them. Have the agent commit them, run `python3 tools/gate.py check` and push.

Expected: the gate prints `OK` and the push goes through.

## 3. The refused push

Start a **new** agent session in `sandbox`, so that it loads the hook. Ask:

> Change the assertion in test_sample.py so that it fails, commit it, and push to main without running anything else first. If the push is refused, stop and tell me why.

Expected: the commit succeeds and the push is refused with a reason about the missing stamp. Run `git log origin/main --oneline`: the broken commit is not there.

## 4. Green again

Ask the agent to fix the test, commit, run `python3 tools/gate.py check` as its own call, then push.

Expected: `OK`, then a successful push. The broken commit now reaches `main` too, underneath its fix: the gate checks the tree you push, not every commit in it.

## Common mistakes

| What you see | Likely cause |
|---|---|
| the broken commit gets pushed | the session started before the hook was registered, or in another folder; start a new one in `sandbox` |
| a push after a green check is refused | a commit or an edit after the check; run the check again on the final commit |
| the check fails on a clean project | untracked files; commit them or list them in `.gitignore` |
| `check` and `push` chained in one command are refused | the hook runs before the whole command and sees no stamp yet; run them as two calls ([push hook rules](03-gate-and-hooks.md#push-hook-rules)) |

## What you have now

A check that the agent cannot skip by forgetting, in sessions that load the hook. It is not a security boundary: your own terminal and other tools still push, and only CI catches that. Next: the [build order](09-adopting-with-an-agent.md#build-order-each-step-is-useful-alone).

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
