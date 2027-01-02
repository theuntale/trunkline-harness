# 06 Token economy

Measured on the owner's own sessions: most of the cost is **cache reads of long sessions** and **fixed startup context** (system prompt, tools, MCP, skills, `CLAUDE.md`), not tool output. Typical numbers: fixed context 65-75 % of input, Bash output 2-4 % of cost. So the levers are short sessions, small fixed context and cheap default models.

## What is counted

A **call** in these documents is one **model call**: one response of the model, counted once by its message id, however many tool calls it holds. The budget hook, the daily report and the hand-off limits count this. The one other counter is the CI-verdict limit, which counts blocking commands ([04](04-task-factory.md#ci-verdict)).

The context limits (200k, 266k) were set for a large context window; scale them to the window of your model (recommendation).

## Rules and their mechanisms

| Rule | Mechanism |
|---|---|
| One task per thread | dispatcher opens a thread per task; the budget hook reminds |
| Soft limit 60 calls or 200k context: finish the step, take nothing new | PostToolUse hook injects a reminder into the model and a message to the user |
| Hand off at 100 calls or 266k; repeat every 40 | same hook |
| 120 calls | not a limit inside the session: the daily report flags it as runaway |
| Block at 200 calls | PreToolUse hook denies all tools except `git` and harness scripts; model writes the handoff (the one write path left open, see [03](03-gate-and-hooks.md#session-hooks)) and ends |
| Subagents default to the cheap model | `CLAUDE_CODE_SUBAGENT_MODEL` in settings |
| Search agent on the smallest model | project agent file overrides the built-in |
| Opus-class only for design, architecture, a bug after two failed cheap tries, the blind judge | explicit `model` on thread start; reason in one line |
| Top tier only if the owner asks | never default, scheduled or subagent |
| Deterministic work as scripts | gate prints `OK` or the error lines and a short tail |
| Never wait or poll | pre-tool hook denies watch/poll/long sleep and extra blocking CI waits |
| `/clear` between tasks; `/compact <focus>` only to continue the same task | rule |
| Concise output style | settings `outputStyle` |

Model order for a subagent (Claude Code sub-agents documentation, checked 2026-12): per-call `model`, then the agent file's `model`, then `CLAUDE_CODE_SUBAGENT_MODEL`, then the main model. Setting `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` makes the variable win over the agent file and per-call choices, so leave it unset if a project's own agent should keep its model.

## Task classes and escalation

| Class | Model |
|---|---|
| gate, lint, CI digests | none (scripts) or a small local model |
| search, read-only subagents | smallest |
| coordinator, routine threads, reviews R0/R1, long-job collect, scheduled tasks | default (mid) |
| design, cross-repo architecture, deep review of a design no tool can check, bug after two failed tries | strong |
| top tier | owner's explicit request |

De-escalate at once: a strong-model thread ends with a written plan, implementation runs in a fresh default-model thread. Target: strong-model share under 20 % of spend.

## Accounting (no model, no network)

A stdlib script reads session transcripts (`message.usage` of assistant entries, deduplicated by message id) and per-session summary files (counts only), because cloud containers disappear and transcripts are cleaned after about a month. Commands: `line` (one line for a task's final report), `report` (totals, cache hit rate, median startup context, cost per project and model, hints), `context` (what the repo loads every turn), `trend` (work volume vs context growth), `daily` (tokens and list-price cost per day and project, runaway sessions, strong-model share), `cloud` (record a cloud thread's cumulative usage).

Cost is a list-price equivalent, a weight for comparison, not a bill.

Hints are rules over measured numbers: fixed context over 40k; `CLAUDE.md` chain over ~2.5k per turn; skill description over ~120 tokens; skill file over 500 lines or 20 KB; skills unused 14+ days; cache writes over 15 % of input; sessions of 100+ turns over 30 % of cost; subagents over 20 %; wide tool output over 4k chars per call.

Tool-output compressors were evaluated and rejected for now: they touch only 2-4 % of cost.

## Savings ledger

Every commit that touches `CLAUDE.md`, agents or `.claude/` is measured before and after: per-turn context and each skill body size. Use (turns, activations) comes from measured sessions after the commit. The report states estimated saving per change, so context diets are judged by data, not by feel.

## Local model for read-a-lot, return-little jobs

A small local model (summarize, extract, classify, log triage) runs on the owner's machine through a CLI. Policy: never delegate design, architecture, economy or final narrative; its output is unverified; logs over ~200 lines go to a cache file and are summarized. Rows tagged `auto+local` run there at no token cost. Benchmarks decide which model.

## Cloud threads

No hooks load in multi-repo cloud threads, so they are not blocked; the daily report flags them instead (local sessions of 120+ calls, cloud sessions over a few dollars a day). Each cloud thread's cumulative usage is recorded at close.

**Lifting the block.** Only the owner can, from a terminal of their own, by adding calls to the blocked session; the budget gate refuses that command when the agent sends it.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
