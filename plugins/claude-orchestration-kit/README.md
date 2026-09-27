# claude-orchestration-kit (EXPERIMENTAL)

## What it is

An agent-tree orchestration setup, launched with a single command:

```
/orchestrate <task>
```

The main session plans and reviews, three subagents (`explorer`, `worker`,
`researcher`) execute on medium reasoning. The main session itself handles
the three decision points (plan choice, repeating error, done check). If the
project has a `CONTEXT.md` glossary at the repo root, every agent reads it
and reuses its terms.

## Reference diagram

The plugin is derived from this agent tree:

![Claude Code agent tree · Opus 5.5 + Fable on call](docs/agent-tree.png)

> Plan on high. Delegate on medium. Keep Fable on call.

**Deviation from the diagram:** the Fable advisor is intentionally left out,
so `/orchestrate` never triggers Fable calls (not included in my plan). The
three moments the diagram assigns to Fable are handled by the main session
on Opus 5.5 · high.

| Role | Model · effort | Job |
| --- | --- | --- |
| Main session | Opus 5.5 · high | Plan, delegate, review + verify, decision points |
| `explorer` | Opus 5.5 · medium | Read code |
| `worker` | Opus 5.5 · medium | Edits + tests |
| `researcher` | Opus 5.5 · medium | Look up docs |

Models and effort are pinned in frontmatter: `/orchestrate` runs on
`claude-opus-5-5` · `high` for its turn (your session settings are restored
afterwards), the subagents on `claude-opus-5-5` · `medium`.

## Install

```
/plugin marketplace add mattiapispisa/mp-marketplace
/plugin install claude-orchestration-kit@mp-marketplace
```

This gives you the `/orchestrate` command and the
`explorer`/`worker`/`researcher` subagents, in any repo where the
plugin is enabled. No per-repo setup needed.

## Updating

See [CHANGELOG.md](CHANGELOG.md) for what changed in each version.

```bash
claude plugin marketplace update mp-marketplace
claude plugin update claude-orchestration-kit@mp-marketplace
```

## Uninstall

```bash
claude plugin uninstall claude-orchestration-kit@mp-marketplace
```
