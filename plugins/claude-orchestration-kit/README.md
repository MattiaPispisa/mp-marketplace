# claude-orchestration-kit (EXPERIMENTAL)

Personal, work-in-progress Claude Code plugin. Not vetted for team/production
use — published mainly so it's installable across my own repos without
copy-pasting `.claude/` by hand. Use at your own risk, expect breaking
changes without notice.

## What it is

An agent-tree orchestration setup: a main session that plans and reviews,
three subagents (`explorer`, `worker`, `researcher`) that execute on medium
reasoning, and an `advisor` consulted only at three checkpoints (plan choice,
repeating error, done-check) — plus a grep-first search discipline and an
optional shared `CONTEXT.md` domain glossary per project.

## Reference diagram

The plugin is derived from this agent tree:

![Claude Code agent tree · Opus 5.5 + Fable on call](docs/agent-tree.png)

> Plan on high. Delegate on medium. Keep Fable on call.

| Role | Model · effort | Job |
| --- | --- | --- |
| Main session | Opus 5.5 · high | Plan, delegate, review + verify |
| `explorer` | Opus 5.5 · medium | Read code |
| `worker` | Opus 5.5 · medium | Edits + tests |
| `researcher` | Opus 5.5 · medium | Look up docs |
| `advisor` | Fable · on call | Before picking a plan, when an error repeats, before calling it done |

Subagent model and effort are set in each agent's frontmatter
(`model: claude-opus-5-5`, `effort: medium`). The main session's model and
effort are yours to set (`/model`, `/effort high`).

## Install

```
/plugin marketplace add mattiapispisa/claude-marketplace
/plugin install claude-orchestration-kit@mattiapispisa-marketplace
```

This gives you the `/orchestrate` and `/advisor` commands, and the
`explorer`/`worker`/`researcher`/`advisor` subagents, in any repo where the
plugin is enabled.

## Manual step: project rules

Plugins ship commands, agents and skills — they don't write into a target
repo's own `CLAUDE.md`. To get the orchestration *rules* (when to delegate,
grep-first discipline, the three advisor checkpoints) applied automatically
in a given project, copy them in once per repo from a clone of this
marketplace:

```bash
cp plugins/claude-orchestration-kit/CLAUDE.md.reference /path/to/your-repo/CLAUDE.md   # or append if one exists
cp plugins/claude-orchestration-kit/CONTEXT.md.template /path/to/your-repo/CONTEXT.md  # optional, fill in as needed
```

## Updating

```bash
claude plugin marketplace update mattiapispisa-marketplace
claude plugin update claude-orchestration-kit@mattiapispisa-marketplace
```

## Uninstall

```bash
claude plugin uninstall claude-orchestration-kit@mattiapispisa-marketplace
```
