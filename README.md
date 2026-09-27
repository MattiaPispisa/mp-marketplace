# mp-marketplace (EXPERIMENTAL)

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
