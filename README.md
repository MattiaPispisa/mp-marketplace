# mp-marketplace (EXPERIMENTAL)

## Plugins

| Plugin | Description |
| --- | --- |
| [`agentic-workflow`](plugins/agentic-workflow) | Plan → execute → verify: `/blueprint` writes an agreed plan file, `/execute-plan` runs it through subagents, `/orchestrate` drives the `explorer`/`worker`/`researcher` agent tree (Opus 5.5). No Fable advisor. Formerly `claude-orchestration-kit`. |

## Install

> Upgrading from `claude-orchestration-kit`? See [Migrating from 0.1.x](plugins/agentic-workflow/README.md#migrating-from-01x).

Inside a Claude Code session:

```
/plugin marketplace add mattiapispisa/mp-marketplace
/plugin install agentic-workflow@mp-marketplace
```

Or from the shell:

```bash
claude plugin marketplace add mattiapispisa/mp-marketplace
claude plugin install agentic-workflow@mp-marketplace
```

## Update

```bash
claude plugin marketplace update mp-marketplace
claude plugin update agentic-workflow@mp-marketplace
```

## Uninstall

```bash
claude plugin uninstall agentic-workflow@mp-marketplace
claude plugin marketplace remove mp-marketplace
```
