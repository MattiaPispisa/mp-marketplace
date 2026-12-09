# agentic-workflow (EXPERIMENTAL)

> Formerly `claude-orchestration-kit` — see [Migrating from 0.1.x](#migrating-from-01x).

## What it is

A plan → execute → verify workflow for Claude Code, built on an agent tree:

| Skill | What it does |
| --- | --- |
| `/blueprint <context + goal>` | Writes an agreed, executable plan to `.claude/plans/<slug>.md`. Checks that all provided context is readable (stops otherwise), resolves every doubt one question at a time, agrees the execution rules, then re-reads the plan (itself + a fresh reviewer subagent) until it is coherent and doubt-free. It only plans. |
| `/execute-plan [plan-file]` | Runs the plan step by step following the rules recorded in it, validates each step independently, and keeps the plan's progress log up to date so work can resume any time. |
| `/orchestrate <task>` | Runs one task (or one complex/delicate plan step) through the full agent tree: plan, delegate to subagents, review and verify. |

Skills can also be invoked namespaced (`/agentic-workflow:blueprint`, …) if
a bare name collides with another command.

### The plan file

Every plan written by `/blueprint` has the same sections: Goal, Context
(sources verified readable), Scope, Decisions (each doubt resolved with you),
Execution rules, Steps (each with mode, instructions, done-when, validation)
and, at the bottom, the **Progress log** with the next step.

The execution rules are agreed per plan, recommended from the project (CI,
`CLAUDE.md`, package scripts, available agents/skills/MCP), otherwise these
defaults:

| Rule | Default |
| --- | --- |
| Agent management | The main session does no work: one subagent per step, then the main session validates and moves on |
| Step validation | Automated tests written for the step + existing suite |
| Next step | A commit |
| Final validation | Same as step validation, on the whole result |
| Plan file in git | Asked every time (versioned or local) |
| Complex / delicate steps | Proposed to run via `/orchestrate` |

Example of rules a user might set for one plan: "subagents per step",
"validation also uses mcp-chrome", "next step = commit and push",
"final validation = tests and linter".

## Reference diagram

The agent tree is derived from this diagram:

![Claude Code agent tree · Opus 5.5 + Fable on call](docs/agent-tree.png)

> Plan on high. Delegate on medium. Keep Fable on call.

**Deviation from the diagram:** the Fable advisor is intentionally left out,
so nothing in this plugin triggers Fable calls (not included in my plan). The
three moments the diagram assigns to Fable are handled by the main session.

| Role | Model · effort | Job |
| --- | --- | --- |
| `/orchestrate` main session | Opus 5.5 · high | Plan, delegate, review + verify, decision points |
| `/blueprint`, `/execute-plan` | inherit from your session | Plan writing / plan execution |
| `explorer` | Opus 5.5 · medium | Read code |
| `worker` | Opus 5.5 · medium | Edits + tests |
| `researcher` | Opus 5.5 · medium | Look up docs |

If the project has a `CONTEXT.md` glossary at the repo root, every agent
reads it and reuses its terms.

## Install

```
/plugin marketplace add mattiapispisa/mp-marketplace
/plugin install agentic-workflow@mp-marketplace
```

## Migrating from 0.1.x

The plugin was renamed (the `claude-` prefix is reserved and fails
`claude plugin validate`), so the old install must be replaced:

```bash
claude plugin marketplace update mp-marketplace
claude plugin uninstall claude-orchestration-kit@mp-marketplace
claude plugin install agentic-workflow@mp-marketplace
```

`/orchestrate` keeps working as before.

## Updating

See [CHANGELOG.md](CHANGELOG.md) for what changed in each version.

```bash
claude plugin marketplace update mp-marketplace
claude plugin update agentic-workflow@mp-marketplace
```

## Uninstall

```bash
claude plugin uninstall agentic-workflow@mp-marketplace
```
