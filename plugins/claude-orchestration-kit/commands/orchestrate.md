---
description: Run a task through the full agent tree — plan (high), delegate to explorer/worker/researcher (medium), review and verify (high).
argument-hint: <task>
model: claude-opus-5-5
effort: high
disable-model-invocation: true
---

Task: $ARGUMENTS

Follow this sequence. Do not skip steps even if a step feels unnecessary for
a small task — say why you're skipping it instead of silently omitting it.

## 0. Load shared context
If `CONTEXT.md` exists at the repo root, read it before planning and reuse
its terms in every subagent brief. If it doesn't exist and this task turns
up non-obvious domain vocabulary, suggest creating one at the end — don't
stop to create it mid-task unless asked.

## 1. Plan (this session, high reasoning)
Decompose the task into subtasks and classify each one:
- read-only exploration across >3 files or an unfamiliar part of the repo → `explorer`
- a concrete edit + verification loop (implement + test) → `worker`
- an external lookup (docs, API reference, web) → `researcher`
- a single, local, well-understood edit → do it yourself (delegating it just
  burns a round trip)

If there is more than one reasonable overall approach, commit to one: say
which you pick, why, and the concrete failure mode of the one(s) you didn't
pick. If the choice is hard to reverse and the brief doesn't settle it, ask
the user before locking in the plan.

## 2. Delegate (subagents, medium reasoning)
Dispatch subagent calls. Batch independent ones in parallel. Subagents share
no context with you or each other, so every brief must include:
1. The concrete goal and how you'll know it's done.
2. Exact file paths / URLs already known — don't make it rediscover them.
3. What to hand back: a short report, not a narrated log.

When you search yourself, grep first: narrow with `Grep`/`Glob`, then `Read`
only the range that matters.

## 3. Handle failures
If a subagent reports a repeating error (same failure twice), stop
delegating further attempts at it. Lay out exactly what was tried and what
failed, then look for the assumption nobody has questioned yet — not a third
variant of what's already failed twice. If you still can't break it, report
the blocker to the user with those specifics.

## 4. Review and verify (this session, high reasoning)
Do not relay subagent self-reports as-is. Independently check: re-read
changed files, re-run tests/build, or re-verify research claims against
the primary source. This is where you catch a subagent that reported
success incorrectly.

## 5. Done check
Before telling the user it's finished, re-read the original ask and check
the result actually satisfies it, not just that it runs. Flag anything
irreversible that wasn't double-checked (deletes, sends, force-pushes, prod
changes). Then report: what was done, verification performed, and any open issues —
no step-by-step narration of how you got there.

