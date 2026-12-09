# Changelog

All notable changes to this plugin are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [0.2.0] - 2026-12-09

### Added

- `blueprint` skill: turns a context + goal into an executable plan file
  (`.claude/plans/<slug>.md`). Gates on missing context/goal and on
  unreadable context, resolves doubts one question at a time, agrees the
  execution rules (agents, step validation, next step, final validation,
  plan in git, `/orchestrate` for complex steps), and re-reads the plan with
  a fresh reviewer subagent until it is coherent. Ships a plan template and
  an execution-rules reference.
- `execute-plan` skill: runs a plan step by step following its recorded
  rules, validates each step independently and keeps the progress log
  current.
- `blueprint` runs only when invoked explicitly (`/blueprint`):
  `disable-model-invocation: true`, so Claude never starts it on its own.

### Changed

- `explorer`, `worker`, `researcher` and `/orchestrate` now use the `opus`
  model alias instead of the pinned `claude-opus-5-5`, so they follow the
  latest Opus without plugin updates.
- **Renamed the plugin** from `claude-orchestration-kit` to
  `agentic-workflow`: it now covers plan → execute → verify, and the
  `claude-` prefix is reserved for plugin names. Reinstall required (see
  README).
- `/orchestrate` moved from `commands/` (legacy) to `skills/orchestrate/`,
  and can now be invoked by the model, so `execute-plan` can run complex or
  delicate plan steps through it. Its description limits it to explicit use
  and plan steps. It gained a section on running a single plan step.

## [0.1.0] - 2026-09-27

### Added

- First version of the orchestrator: the `/orchestrate <task>` command,
  pinned to Opus 5.5 · high, which plans, delegates, reviews and verifies.
- `explorer`, `worker` and `researcher` subagents on Opus 5.5 · medium.
- Reference agent-tree diagram in `docs/agent-tree.png`.
