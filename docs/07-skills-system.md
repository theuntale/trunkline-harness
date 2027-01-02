# 07 Skills system

This repository publishes its core process skills in [plugins/harness-core](../plugins/harness-core/skills) with a marketplace file, so they install as a plugin.

## Layout

One **central skills repository** is the single source of truth.

```
plugins/<plugin>/skills/<skill>/SKILL.md      the skill (+ references/, scripts/ if needed)
standard/                                      the managed CLAUDE.md block, harness scripts, workflows
tools/sync                                     copies skills + standard into a project
docs/skill-meta/<skill>.json                       reuse verdict (+ size cap) per skill
archive/<plugin>/<skill>                       skills no project lists (kept, not shipped)
```

Plugins group skills by domain (development process, media, a game, GUI, docs, third-party). The repo doubles as a Claude Code plugin marketplace, so a person can install a plugin without sync.

A project lists what it needs in `.claude/skills.txt`, one skill name per line. Sync copies exactly those into `.claude/skills/`, removes unlisted copies (except `keep: <name>` for a project-owned skill), and records the source commit in a stamp file. `--check` exits non-zero if any copy differs.

## Why copies and not a plugin install

Our projects get their skills as copies committed to each repository, made by a sync script. We built the plugin route too, measured it and went back (December 2026).

- **Tokens.** A session reads the name and description of every skill it has. A plugin enabled for the account brought its whole pack into every project; a copy brings only what the project lists. For one pack of 13 media skills, added up over four projects: about 4,400 tokens as a plugin, about 1,850 as copies. This is an estimate from text length (characters / 4), not from usage reports.
- **Little work saved.** Over 14 days each project had 57 to 78 skill and sync pull requests. Moving the media and development skills to plugins would have removed at most one per project: the same pull request still carries the rules block, scripts and workflows, which a skills plugin does not.
- **Cloud sessions.** Skills committed in the repository load there. We could not confirm that plugins declared in a repository's settings do; plugins enabled for the claude.ai account did (`Checked: 2026-12`, tried once).
- **Version and checks.** Each project is at a commit of its own history, and CI can compare the copies with the source.

The price is a sync script to write and keep, and a pull request per project for every change.

**When a plugin is the better choice:** you want to try or share a few skills without building anything, most of your sessions need the whole pack, the pack is small, or skill-only updates are a large share of your sync traffic. That is why the process skills here are also published as a plugin. Do not install a skill both ways: it loads twice.

## Rules for skills

- Never edit a copy in a project. A wrong skill is marked (`usage mark <skill> problem "<why>"`), the task is finished, and the fix goes to the central repo.
- Frontmatter: `name`, `description` (third person: what it does, `Use when ...`, `Not for ...`; up to 500 characters; specific nouns, no words that match every task).
- Core `SKILL.md` up to about 5 KB and a hard limit of 500 lines. Details go to `references/`, one level deep, each linked with "read when X".
- Add only what the model does not already know. Prefer a default over a menu. A script or test beats prose.
- No project names, paths, personal data or secrets inside skills. A skill used only by the central repo carries `metadata: scope: central` and is listed by no project.
- Third-party skills only with a commercial-use licence (MIT, Apache-2.0, BSD, CC0, CC BY), recorded in `NOTICE` with the author's licence file kept.
- Every skill in `plugins/` is listed by at least one project, except `scope: central` ones; otherwise it moves to `archive/`.

## Improving a skill (the loop)

1. Inventory: usage report, sizes, which projects list it. Rank: marked problems, then used often and heavy.
2. Find the gap with evidence: a problem mark, a failed run, a baseline failure on 2-3 realistic tasks, or a measurable defect (description too long, size over budget, duplicate, stale tool). No evidence, no edit.
3. Research sources only for the gap; primary sources first, dates checked, a key claim needs two independent sources or one primary.
4. Before editing, read the **journal of rejected edits** (one line each: skill, what was tried, why it was not taken), so the same idea does not come back without new evidence. For a real failure, first add a behaviour case in another situation than the failure's own and see it fail on the current text; passing already means the skill is not the cause. Proof of a failure is the owner's words or a failed check, never the agent's own account.
5. Edit within budgets; net size must not grow without a baseline failure that justifies it.
6. Check before and after: the same cases run with the old text, the new text and no skill, including one should-not-trigger prompt; grade blind where possible.
7. Ship: one changelog line per change, commit, gate `OK`, push; sync does the rest. Cadence: top three candidates a month, or right after a problem mark; do not polish a skill unused for 60 days: ask the owner whether to archive it (move, never delete).

### Comparing an edit

Ours has a script for step 6: it takes a changed skill's behaviour cases, runs them as old text, new text and no skill, and grades the answers. A difference of fewer than two answers is `no effect`; `helped` and `hurt` need at least two. A second report lists the closest pairs of skills by name and description, so that a person or an agent gives a verdict on possible duplicates. Both only warn. Cost in our cloud sessions: about 85,000 tokens per fresh agent, about 0.5 million per edited skill with two runs, much less where the model can be called directly. We have not measured that this changes how good the skills are: the first comparisons showed `no effect` because the cases were too easy.

## Intake and reuse (every new skill)

Whenever anyone adds a skill (a project proposing one, a third-party skill), it is reviewed for **reuse**: does another project have the same need? A keyword-based tool proposes candidates (hint only); a verdict is recorded per skill in the reuse file; a test requires a verdict for every skill. If useful elsewhere it is offered or shipped to those projects.

## Sync automation

The sync runs nightly, once per project: it opens **one standing pull request per project** (the same branch is updated, not a new PR each night) with `automerge`, behind that project's own gate and queue. A project that holds the landing lock is skipped and synced next night; a project on a pinned version stays on it. A change a project needs today (a fix to revert, landing or the gate) is shipped by dispatching the sync for one project at a time right after it is on a green `main`; a label on the PR can do this automatically. A project with its own landing process is synced last, after its owner says `main` is quiet.

The sync copies skills to every project that lists them, behind each project's own gate, and opens an issue on failure. The sync writes a stamp with the source version next to the copies and commits it with them; solve a conflict in it by running the sync again, not by hand. It also writes a short "Which skill when" table into the project's rules file, built from the skills that project lists. A risky change (hooks, settings) is canaried on the project with the fastest CI first.

## Usage tracking

A tiny local log, written by async hooks, no model, no server; the logging itself uses no network (the ship step below does push to your own repository). Events: skill activated (by the model or by a typed command), activation failed, tool failed later in a session that loaded a skill, a normalised failure signature, session end, an explicit mark, a sync. Fields: schema version, UTC time, event, skill, source, scope, source commit of copies, project folder name, random device id, hashed session id, subagent type. Never stored: prompts, arguments, tool input or output, code, paths or transcripts. One JSONL per month and device; a ship step copies new events to a data branch so cloud sessions count too.

**Owner corrections.** One more hook, on prompt submit, marks the last loaded skill as a problem (flagged as automatic) when the user's prompt opens like a correction, once per skill and session. It reads the prompt to match it and stores none of it. Such a mark is a lead, not evidence: confirm it with the user's words before editing. It works only where session hooks load.

Reports: which skills are used, which are dead weight (unused 14-60 days), problem marks, activation failures, and repeating tool-failure signatures across sessions (a failure that repeats in three or more sessions deserves a rule, test or skill line). Coverage is counted from hook events only, so hookless sessions are reported as unknown, not as unused.

## Phone and web chat

Skills can be bundled as zips (Claude Code-only frontmatter keys stripped) and uploaded to the account for use in chat. Do not upload one a project already syncs unless it is needed on the phone.

## Task wiring

Tasks and skills meet in three places:

| Place | How |
|---|---|
| Task row | the task file names the skill to load (`Use skill X`); the dispatcher brief repeats it |
| Skill description | the trigger wording makes the model load it at the right moment (`Use when taking a backlog task by ID`) |
| Gate | skill-independent rules live in the gate, so a missing skill does not drop a rule |

The managed `CLAUDE.md` block is deliberately short (it is re-read every call); everything detailed lives in skills that load on demand.

## Settings in `skills.txt`

Besides skill names, `.claude/skills.txt` holds one `key: value` line per setting (`check:` may be repeated: the first whose program is found runs). The common ones, with what a project gets when the line is absent:

| Line | Default | What it does |
|---|---|---|
| `check: <command>` | none: the gate fails | the project's check ([03](03-gate-and-hooks.md#gate)) |
| `red-main: block\|warn\|off` | `warn` | pushes while `main` is red ([02](02-workflow.md#red-main)) |
| `secret-scan: warn\|fail\|off` | `warn` | secret scan in the gate |
| `risk-pin: warn\|fail\|off` | `warn` | a risky change without a test |
| `destructive-guard: off\|warn\|on` | `warn` | [guard for destructive commands](03-gate-and-hooks.md#guard-for-destructive-commands) |
| `check-cache: off\|observe\|on` | `observe` | reuse of a passed check |
| `dispatch: on` | off | unattended [dispatcher](04-task-factory.md#dispatcher) and writing stale release |
| `wip: N`, `cap: N` | 1, 4 | claimed rows at once, claims per day |
| `claim-ttl: <hours>` | 6 | when a claim counts as stale |
| `repair: observe\|on\|off` | `observe` | [stuck pull requests](04-task-factory.md#stuck-pull-requests) |
| `queue-max: N` | off | no new task while more pull requests are open |
| `landing: observe\|on\|off` | `observe` | merge only a head that contains `main` |
| `auto-revert: observe\|on\|off` | `observe` | [automatic revert](02-workflow.md#automatic-revert) |
| `ci-max-wait: <minutes>` | 9 | cap of the one blocking CI wait |
| `ci-silent: warn\|pending` | `warn` | a push workflow with no run: named only, or holds the [verdict](04-task-factory.md#ci-verdict) as pending |
| `backlog-writer: actions` | off | [Quartermaster](04-task-factory.md#one-writer-for-the-backlog-quartermaster) |
| `skills-version: main\|latest\|vX.Y.Z` | `main` | which release the project follows |

A mode line that is missing or misspelled gives its default, so a rule does not start to fail by surprise.

How to share one set of skills across projects, people and tools (marketplace, synced copies, submodule, shared folder, organisation settings, an `AGENTS.md` index), with a table to choose a way: [SHARING.md](https://github.com/theuntale/scriptless-devops-skills/blob/main/docs/SHARING.md).

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
