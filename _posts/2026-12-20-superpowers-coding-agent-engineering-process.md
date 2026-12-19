---
layout: post
title: "Superpowers: make your coding agent follow an engineering process"
description: "Superpowers is an open-source skill set that makes a coding agent investigate, plan and test first. How it works, how to install it, and how I'd use it for performance work."
date: 2026-12-20 01:52:23 +0400
author: azmat
tags: [AI, Performance, Load Testing]
image: '/images/superpowers.webp'
featured: false
toc: true
---

A coding agent asked to fix a slow endpoint will often guess, edit and declare victory. Superpowers is an open-source set of skills that makes it investigate, plan, test and show evidence first. This post covers how it works, how to install it, and how I would apply it to performance work.

As a performance engineer, my view is that a fix without a measurement is only a hypothesis. An agent produces plausible hypotheses faster than anyone can check them by eye. The process around it has to do the checking.

## What Superpowers is

[Superpowers](https://github.com/obra/superpowers) is a plugin of composable skills plus a short set of startup instructions. Jesse Vincent and the team at Prime Radiant build it, and it is MIT licensed. This post describes version 7.1.0, released on 11 December 2026.

A skill is a Markdown file, `SKILL.md`, with a name, a description and a procedure. The description says when to use it. The agent reads the full procedure only when the task matches.

The piece that ties it together is a session-start hook. In Claude Code it runs at startup, after `/clear` and after compaction. It loads a skill called `using-superpowers`, which tells the agent to check for a relevant skill before it responds or acts. You do not have to remember any commands.

Your own instructions still win. Superpowers states that `CLAUDE.md`, `AGENTS.md` and direct requests take precedence over its skills.

For performance work this matters because the expensive mistake is rarely bad syntax. It is a confident fix for the wrong bottleneck.

## Install it

In Claude Code, install from Anthropic's official plugin marketplace:

```text
/plugin install superpowers@claude-plugins-official
```

Or use the project's own marketplace:

```text
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace
```

Other harnesses have their own commands. Install it separately in each one you use.

| Harness | Command |
|---|---|
| Cursor | `/add-plugin superpowers` |
| Codex CLI | `/plugins`, then search for superpowers |
| GitHub Copilot CLI | `copilot plugin marketplace add obra/superpowers-marketplace`, then `copilot plugin install superpowers@superpowers-marketplace` |
| Gemini CLI | `gemini extensions install https://github.com/obra/superpowers` |

The [README](https://github.com/obra/superpowers#installation) lists the rest.

**Check that it works.** Start a new session and ask for something with real choices in it, such as "Add rate limiting to our API". The agent should announce that it is using the brainstorming skill and ask questions before writing code. Very small requests can skip this by design, so a tiny test prompt may not trigger it.

## The workflow

A feature request moves through six stages, each backed by a skill.

1. **`brainstorming`** restates what you want, asks only what changes the build, and compares approaches. A fix small enough to show in one message skips the design document.
2. **`writing-plans`** splits the approved design into small tasks with file paths, interfaces, tests and verification steps.
3. **`using-git-worktrees`** sets up an isolated branch and checks that tests pass before any change.
4. **`subagent-driven-development`** gives each task to a fresh subagent and reviews it. **`executing-plans`** does it all in one session with one final review. Both use `test-driven-development`.
5. **`requesting-code-review`** checks the branch against the plan. Critical issues block progress.
6. **`finishing-a-development-branch`** verifies tests and asks whether to merge, open a PR or keep the branch.

At stage 2 you choose how to execute. Subagents are more thorough and cost more. Inline execution is cheaper and faster, but nothing independent looks at the work until the end.

## Two skills on a latency regression

To try the method, I had an AI assistant build a small synthetic service: a Python HTTP search endpoint over SQLite with 200,000 orders. The "release" made the customer search case-insensitive. It followed the skill files by hand in a compressed form, not through the installed plugin, and every number below comes from that one session on a two-core cloud machine.

### `systematic-debugging`

The change between builds is one line:

```sql
-- before
WHERE customer_code = ?
-- after
WHERE lower(customer_code) = lower(?)
```

Three runs per build, 2,000 requests each after 200 warm-up requests, 4 concurrent clients, no errors.

| Build | Requests/s | p50 ms | p95 ms | p99 ms |
|---|---|---|---|---|
| Before | 1449 to 1510 | 2.5 to 2.6 | 4.2 to 4.5 | 5.5 to 6.3 |
| Regressed | 57 to 59 | 65.5 to 67.1 | 118.6 to 121.0 | 141.1 to 143.8 |
| Fixed | 1445 to 1536 | 2.5 to 2.6 | 4.2 to 4.5 | 5.2 to 6.0 |

1. **Root cause.** The query plan changed from `SEARCH orders USING INDEX` to `SCAN orders`.
2. **Pattern.** The old query works because it compares the indexed column directly. Wrapping the column in `lower()` hides it from that index.
3. **Hypothesis.** An index on the expression will restore the search. The tempting alternative, `COLLATE NOCASE` on the comparison, still showed a full scan.
4. **Fix.** First a check that fails on the query plan, then one change.

```python
plan = db.execute("EXPLAIN QUERY PLAN " + SQL, ("x",)).fetchall()
assert "SEARCH orders USING INDEX" in plan[0][3]
```

```sql
CREATE INDEX idx_orders_customer_lower ON orders(lower(customer_code));
```

### The data volume trap

The comparison was repeated with 2,000 rows. p99 moved from 4.4 to 4.7 ms before, to 5.6 to 5.8 ms after. A 10 ms budget would have passed the regression that costs about 140 ms at 200,000 rows.

My takeaway: put the data volume in the spec, and pair every latency threshold with a structural check such as the query plan.

## Write your own skill

Superpowers gives you the process. Your team's knowledge goes in your own skills. In Claude Code, a personal skill lives in `~/.claude/skills/`, and a project skill in `.claude/skills/` inside the repo.

Here is a small one for judging load test results. Save it as `.claude/skills/load-test-review/SKILL.md`:

```markdown
---
name: load-test-review
description: Use when comparing load test runs or claiming a change improved or regressed performance
---

# Load test review

1. Confirm both runs used the same workload, data, environment and duration. If not, stop and say so.
2. Discard the warm-up period from both runs.
3. Report throughput, error rate, p50, p95 and p99. Never report the average alone.
4. Use at least three runs per build and show the spread.
5. If the difference is within the run-to-run spread, call it inconclusive.
```

The description is the trigger. Superpowers' own guidance is to say only when to use the skill, starting with "Use when". If the description summarizes the steps, the agent may follow the summary and skip the file.

Test the skill before you trust it. The `writing-skills` skill applies test-driven development to documentation: give a subagent the task without the skill, watch how it goes wrong, then write the skill and run it again. For the example above, hand it two runs with different data volumes and see whether it notices.

### `load-test-review` on these runs

Applying the five rules of this skill to the table above gave one pass with two caveats.

- **Passed:** same requests, data and machine, warm-up discarded, three runs, and a gap far larger than the run-to-run spread.
- **Duration differed.** The request count was fixed, so the slow build ran much longer than the fast one. Rule 1 asks for the same duration.
- **Closed-loop load.** Four clients wait for each reply, so a slow server receives less traffic. The regressed p99 would likely look worse at a fixed arrival rate. I would add that as rule 6.

## From one cook to a kitchen

A great kitchen does not depend on one brilliant cook. It has prepared stations, written recipes and someone at the pass who sends bad plates back. A small software factory works the same way.

Superpowers supplies much of the kitchen discipline. The performance stations are yours to write; it does not ship them. The skill names in the last column are my suggestions, not skills that exist.

| Kitchen | Factory role | From Superpowers | You add |
|---|---|---|---|
| Head chef | Decides what gets built | Design and plan approval in `brainstorming`, `writing-plans` | A performance budget per endpoint |
| Mise en place | Preparation | `using-git-worktrees`, a clean test baseline | `workload-model`: traffic mix, data volume, baseline run |
| Stations | Specialists working apart | `subagent-driven-development`, `dispatching-parallel-agents` | `query-plan-check`, `profile-review` |
| Recipe cards | Repeatable method | `systematic-debugging`, `test-driven-development` | `regression-triage` |
| The pass | Quality gate | `requesting-code-review`, `verification-before-completion` | `load-test-review` plus a CI script |
| Tasting notes | Learning loop | `writing-skills` | `capacity-report` from production/lab data |

One rule matters most to me: a skill is advice, a gate is code. An agent can misread or skip instructions. The budget check belongs in CI, where a failing script blocks the merge. In Claude Code, hooks can enforce rules that must not be skipped.

Start with one line, not a factory:

1. Pick one endpoint and write its budget: p99, error rate, data volume.
2. Turn that budget into a script that runs on every pull request.
3. Add the `load-test-review` skill so the agent reads results the way you do.
4. Each time a regression escapes, add one check or one rule to a skill, and test it.

## What it costs

- **Tokens and time.** Each subagent and reviewer starts a fresh context. Choose inline execution for small or tightly coupled work.
- **Ceremony.** A design step is wasted on a throwaway question. Version 7.1 shortens this: small fixes can be approved in the first reply, and you can tell it to skip the questions.
- **Strict testing.** The TDD skill deletes code written before its test. Say so up front if you are only spiking.
- **Telemetry.** The optional visual companion loads a logo from the vendor's site, which reveals the Superpowers version in use. Set `SUPERPOWERS_DISABLE_TELEMETRY=true` to stop it. Check your company's rules before installing any plugin.

If a session goes wrong, ask the agent to "figure out what went wrong with superpowers in this session". The `diagnosing-superpowers` skill reads the transcript and reports what happened.

## What to do next

1. Install it and run one real bug through `systematic-debugging`.
2. Write your load testing rules down as one skill, and test it.
3. Compare tokens, time and rework with and without it on similar tasks before you roll it out to a team.

## Limits of this post

It is based on the version 7.1.0 documentation and skill files. The benchmark is a toy: one query, SQLite, and load generator and server sharing two cores. The skills were followed by hand, so it says nothing about how reliably the plugin triggers them or what it costs in tokens.

## Sources

- [Superpowers repository and README](https://github.com/obra/superpowers)
- [Release notes](https://github.com/obra/superpowers/blob/main/RELEASE-NOTES.md)
- [Skill files](https://github.com/obra/superpowers/tree/main/skills)
