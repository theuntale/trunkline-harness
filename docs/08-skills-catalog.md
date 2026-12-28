# 08 Skills and agents catalog

What exists, grouped by purpose, and the task it serves. The core process skills are published as text in [plugins/harness-core/skills](../plugins/harness-core/skills), rewritten in general terms; the linked names below are those. Others live in [scriptless-devops-skills](https://github.com/theuntale/scriptless-devops-skills) or [trunkline-harness-inspector](https://github.com/theuntale/trunkline-harness-inspector). The rest are described only: your agent can write its own from the description (see [09](09-adopting-with-an-agent.md)). Each entry gives the trigger and the contract.

## A. Process skills (the core, adopt first)

| Skill | Trigger | Contract |
|---|---|---|
| [engineering-standard](../plugins/harness-core/skills/engineering-standard/SKILL.md) | unsure how to commit, push, review, set up CI or lint; starting a project | flow of one change, commit format, risk changes, review levels, third-party code, branch hygiene. Detail lives in `references/`, the short rules in the managed block |
| [dev-factory](../plugins/harness-core/skills/dev-factory/SKILL.md) | taking a backlog task by ID, dispatching, closing a thread, writing a row | worker protocol, who decides, task row contract, dispatch rules |
| [handoff](../plugins/harness-core/skills/handoff/SKILL.md) | budget warning, ~100 model calls, before `/clear`, switching threads | one file per task in a fixed folder, up to ~60 lines: goal, state, decisions, dead ends, next steps with exact commands, open questions; written after pushing work, then committed and pushed itself |
| [session-retro](../plugins/harness-core/skills/session-retro/SKILL.md) | a failure, rework, wrong skill or repeated manual step | one lesson, routed to its owner (skill, `CLAUDE.md` line, lessons file, decision record, test), written as a rule with "do instead" and its evidence |
| [skill-improvement](../plugins/harness-core/skills/skill-improvement/SKILL.md) | review or trim skills, after a problem mark | the loop in [07](07-skills-system.md) |
| [systematic-debugging](https://github.com/theuntale/scriptless-devops-skills/tree/main/plugins/core-craft/skills/systematic-debugging) | a bug or failing test, before proposing a fix | reproduce, hypotheses ranked by likelihood, diagnostics, root cause before fix |
| [verification-before-completion](https://github.com/theuntale/scriptless-devops-skills/tree/main/plugins/core-craft/skills/verification-before-completion) | before saying done, committing or opening a PR | run the verification commands and read the output first; evidence before assertions |
| [review-checklist](https://github.com/theuntale/scriptless-devops-skills/tree/main/plugins/core-craft/skills/review-checklist) | review of a whole repo, or of a design no tool can check | does it do what the task says, correctness, tests, project rules, risk areas, security, docs, over-engineering, cost; severity scale; whole-repo review modes R0/R1/R2 with a scope script that skips when nothing is new |
| security-audit | audit of a repo or risky diff | threat model, scanner pass, manual review of trust boundaries, triage, report with severity |
| architecture-decision-records | a significant technical decision | decision record with status, context, options, consequences |
| grill-me | a plan or design to stress-test before commitment | relentless questioning until each branch of the decision tree is resolved |
| [documentation](https://github.com/theuntale/scriptless-devops-skills/tree/main/plugins/core-craft/skills/documentation) | writing READMEs, runbooks, API docs | audience first, one authoritative doc per topic, link instead of duplicate |
| llm-evaluation | measuring prompt or model quality | eval sets, automated metrics, LLM-as-judge with blind order, regression baselines |
| mcp-builder | building an MCP server | tool design, error messages, pagination, tests |
| [process-awareness](../plugins/harness-core/skills/process-awareness/SKILL.md) | the stuck signal fired, two facts contradict, a step is risky or hard to undo | stop and check your own explanation: facts with proof, what would disprove your version, who depends on the change, three ways it breaks, then go on, change, revert or ask |
| [ci-workflows](../plugins/harness-core/skills/ci-workflows/SKILL.md) | adding or editing a CI workflow or runner label | order of work, permissions and tokens, pinned actions, a trial before `main`, proof that a gate fails, back-out |
| incident-postmortem | red `main`, an alert issue, a stuck runner, a failed sync | triage in order, cause, fix, and one lasting change |
| product-brief | an idea or request that will become several backlog rows | one page: problem, user, outcome, measure, non-goals; then rows with testable acceptance |
| owner-review | the owner asks what waits for them | one short list, most unblocking first, with a recommended answer each; answers go back as row statuses |
| working-style | interpreting an owner's request or approval | what a short "yes" approves, what to decide alone, what to leave to the owner, how to report |
| python-testing-patterns, async-python-patterns | writing tests or async code | fixtures, parametrization, TDD; tasks, timeouts, queues |

Skill names are examples; your agent picks its own. Skills added since the first version follow the same rule: one trigger sentence, a contract an agent can check, detail in `references/`. Domain skills for games, media and brand work are in family C and are not part of the core.

## B. Long-job skill (heavy local compute)

[long-jobs](../plugins/harness-core/skills/long-jobs/SKILL.md): batch the work into one job, submit, post id and collect brief, end; collect in a fresh short session; failed or hung means write the cause, resubmit once smaller, second failure goes to the owner. Covers media generation, renders, benchmarks, sweeps.

## C. Domain skills (pattern, not content)

Domain skills turn a craft into rules the agent can follow. Pattern: **craft rules the model gets wrong by default** + **how to check the result with a tool** + **what to ask the owner**.

| Family | Examples of what one skill covers |
|---|---|
| Video and audio production | edit order and rhythm; colour and LUT order; horizon and stabilization diagnosis; loudness and mixing targets; voice scripts for speech synthesis; music prompt writing; publishing checks (title, retention, disclosure); raw ffmpeg recipes; before/after video comparison |
| Image and pixel art | image prompt order and judging takes; pixel palettes, tiles, sprite walk cycles, parallax, lint checks; pixel effects as code |
| Game design | design planning, economy, narrative and localization with decision-status labels (Established / Proposed / Open / Deferred); architecture; level and map composition; tower, wave, monster and animation design; combat feel; UI; visual review with a blind judge |
| Game engine | language pitfalls, headless testing, export pitfalls |
| Web and GUI | anti-"AI look" design rules; redesign of an existing screen; motion design, performance and review; component framework patterns; browser-driven testing |
| Channel or brand | one skill that owns a brand's colours, fonts, titles, descriptions and promotion, plus a retro skill that turns published results into lessons |

Domain skills are not published here, and this repository holds no third-party text. If you adopt a third-party skill in one of these families, check its licence allows your use, keep its notice, list it in your own `NOTICE`, and treat it like any other skill: review it, budget its size, sync it.

## D. Subagents

Rule: an agent exists only if it gives one of three things: **isolation** (reads a lot, returns a verdict), a **fresh eye** (must not see the author's code or intent), or **parallel fan-out** over disjoint paths. A role name alone is not a reason. Deterministic rules (layers, determinism, formats) belong to lint and tests, never to an agent prompt.

| Agent | Model | Tools | Use |
|---|---|---|---|
| Explore | smallest | read-only | any search across many files; keeps only the conclusion in the main context |
| judge | strong (explicit `# opus: reason` comment in the file) | Read only | blind scoring of frames, renders, covers or LLM outputs against a rubric; gets only the artifacts, rubric and references, never code or the author's opinion; run twice with swapped order |
| canon-check | default | read-only | diff-scoped check of a design change against a decision register and terminology list; reports, the thread decides |
| consumer-check | default | read-only + the tool's MCP | does one task with a tool using only its public doc, reports doc gaps as tool requests |
| package engineers | default | edit + shell | parallel work on disjoint packages, with skills preloaded |

Mechanical guard (agents check): front matter has name (equal to the file name), description, model and tools; model is the cheap or default one unless the file carries `# opus: <reason>`; read-only agents have no Edit, Write or notebook tools. Subagents never push, open PRs or edit the backlog; the main thread does. Factory runs use no subagents.

Not built, on purpose: a log-triage agent (shell output is 2-4 % of cost), reviewer agents that duplicate a skill, an agent per repo directory.

Ready-made definitions of the two shared ones: [Explore](../templates/agents/Explore.md), [judge](../templates/agents/judge.md).

## E. Wiring skills to tasks

1. The backlog row's task file names the skills to load.
2. The dispatcher brief carries: task ID, row, docs to read, acceptance command, model, skills.
3. The worker loads `dev-factory` (protocol) plus domain skills; `engineering-standard` only if unsure.
4. A `problem` mark after the task feeds the improvement loop; the usage report decides what is retired.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
