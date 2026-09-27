# mp-marketplace (EXPERIMENTAL)

> **⚠️ Experimental.** This is my personal Claude Code plugin marketplace.
> I'm testing these plugins on my own projects first — they are not vetted
> for team/production use. Expect breaking changes without notice. Use at
> your own risk.

## Plugins

| Plugin | Description |
| --- | --- |
| [`claude-orchestration-kit`](plugins/claude-orchestration-kit) | Agent-tree orchestration: Opus 5.5 main session on high, `explorer`/`worker`/`researcher` subagents on medium, Fable advisor on call. |

## Install

Inside a Claude Code session:

```
/plugin marketplace add mattiapispisa/mp-marketplace
/plugin install claude-orchestration-kit@mp-marketplace
```

Or from the shell:

```bash
claude plugin marketplace add mattiapispisa/mp-marketplace
claude plugin install claude-orchestration-kit@mp-marketplace
```

## Update

```bash
claude plugin marketplace update mp-marketplace
claude plugin update claude-orchestration-kit@mp-marketplace
```

## Uninstall

```bash
claude plugin uninstall claude-orchestration-kit@mp-marketplace
claude plugin marketplace remove mp-marketplace
```
