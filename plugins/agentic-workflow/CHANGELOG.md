# Changelog

All notable changes to this plugin are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-12-10

### Changed

- First stable release: no longer experimental.
- The marketplace was renamed from `mp-marketplace` to `mattiapispisa` (repository `MattiaPispisa/agent-plugins`): reinstall required (see the marketplace README).
- The README now explains how to work with the plugin: plan with `/blueprint`, optionally run the plan with `/execute-plan`, and use `/orchestrate` for complex tasks.

### Removed

- The outdated `docs/agent-tree.png` diagram (it still showed the removed Fable advisor).

## [0.3.0] - 2026-12-10

### Changed

- `/blueprint` questions in Phases 3–4 offer to discuss a doubt in chat (also entered automatically when the doubt is badly posed); the discussion stays on that doubt, closes with a user-confirmed summary, then the doubt list is rebuilt.

## [0.2.0] - 2026-12-09

### Added

- `/blueprint` (explicit-only) writes an agreed plan file in `.claude/plans/`; `execute-plan` runs it step by step with per-step validation and a progress log.

### Changed

- Renamed from `claude-orchestration-kit` to `agentic-workflow`: reinstall required (see the marketplace README).
- `orchestrate` moved from `commands/` to `skills/`, can run single plan steps for `execute-plan`, and it and its agents use the `opus` alias (latest Opus).

## [0.1.0] - 2026-09-27

### Added

- First version of the orchestrator: the `/orchestrate <task>` command,
  pinned to Opus 5.5 · high, which plans, delegates, reviews and verifies.
- `explorer`, `worker` and `researcher` subagents on Opus 5.5 · medium.
- Reference agent-tree diagram in `docs/agent-tree.png`.
