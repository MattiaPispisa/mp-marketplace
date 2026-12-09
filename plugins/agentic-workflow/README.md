# agentic-workflow

Plan → execute → verify for Claude Code: `/blueprint` turns context + goal into an agreed plan file,
`/execute-plan` runs it step by step through subagents with per-step validation, and `/orchestrate`
drives a task through the `explorer`/`worker`/`researcher` agent tree (latest Opus). See [CHANGELOG](CHANGELOG.md).
