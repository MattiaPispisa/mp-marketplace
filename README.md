# claude-marketplace (EXPERIMENTAL)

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
/plugin marketplace add mattiapispisa/claude-marketplace
/plugin install claude-orchestration-kit@mattiapispisa-marketplace
```

Or from the shell:

```bash
claude plugin marketplace add mattiapispisa/claude-marketplace
claude plugin install claude-orchestration-kit@mattiapispisa-marketplace
```

## Update

```bash
claude plugin marketplace update mattiapispisa-marketplace
claude plugin update claude-orchestration-kit@mattiapispisa-marketplace
```

## Uninstall

```bash
claude plugin uninstall claude-orchestration-kit@mattiapispisa-marketplace
claude plugin marketplace remove mattiapispisa-marketplace
```
