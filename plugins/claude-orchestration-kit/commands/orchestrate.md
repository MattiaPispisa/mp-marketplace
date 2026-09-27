---
description: Run a task through the full agent tree — plan (high), delegate to explorer/worker/researcher (medium), consult advisor at the three checkpoints, review and verify (high).
---

Task: $ARGUMENTS

Follow this sequence. Do not skip steps even if a step feels unnecessary for
a small task — say why you're skipping it instead of silently omitting it.

## 0. Load shared context
If `CONTEXT.md` exists at the repo root, read it before planning and reuse
its terms in every subagent brief. If it doesn't exist and this task turns
up non-obvious domain vocabulary, note that at the end as a suggestion to
create one (see `CONTEXT.md.template` in this repo) — don't stop to create
it mid-task unless asked.

## 1. Plan (this session, high reasoning)
Decompose the task into subtasks. Classify each one as: do-it-yourself,
`explorer`, `worker`, or `researcher` (see CLAUDE.md thresholds).
If there is more than one reasonable overall approach, call `/advisor`
before locking in the plan — this is checkpoint 1 of 3, not optional when
a real fork exists.

## 2. Delegate (subagents, medium reasoning)
Dispatch subagent calls. Batch independent ones in parallel. Each prompt
must be self-contained per CLAUDE.md's delegation contract — the subagent
sees nothing else from this conversation.

## 3. Handle failures
If a subagent reports a repeating error (same failure twice), stop
delegating further attempts at it and call `/advisor` — checkpoint 2 of 3.
Feed it exactly what was tried and what failed; don't paraphrase away the
specifics.

## 4. Review and verify (this session, high reasoning)
Do not relay subagent self-reports as-is. Independently check: re-read
changed files, re-run tests/build, or re-verify research claims against
the primary source. This is where you catch a subagent that reported
success incorrectly.

## 5. Done check
Before telling the user it's finished, call `/advisor` — checkpoint 3 of 3
— with the original ask and the finished result, especially if anything
irreversible happened (deletes, sends, force-pushes, prod changes). Then
report: what was done, verification performed, and any open issues —
no step-by-step narration of how you got there.
