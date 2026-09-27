---
description: Run a task through the full agent tree — plan (high), delegate to explorer/worker/researcher (medium), consult advisor at the three checkpoints, review and verify (high).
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

If there is more than one reasonable overall approach and the choice is hard
to reverse, consult the advisor before locking in the plan — checkpoint 1
of 3, not optional when a real fork exists.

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
delegating further attempts at it and consult the advisor — checkpoint 2 of
3. Feed it exactly what was tried and what failed; don't paraphrase away the
specifics.

## 4. Review and verify (this session, high reasoning)
Do not relay subagent self-reports as-is. Independently check: re-read
changed files, re-run tests/build, or re-verify research claims against
the primary source. This is where you catch a subagent that reported
success incorrectly.

## 5. Done check
Before telling the user it's finished, consult the advisor — checkpoint 3
of 3 — with the original ask and the finished result, especially if
anything irreversible happened (deletes, sends, force-pushes, prod changes).
Then report: what was done, verification performed, and any open issues —
no step-by-step narration of how you got there.

## Consulting the advisor
Call the `advisor` subagent only at the three checkpoints above, never for
routine steps. It has no memory of this conversation, so the brief must
state which checkpoint this is (plan choice / repeating error / done check)
and include the concrete material to judge — the candidate plans, the
failed attempts, or the original ask plus the finished result. Treat its
verdict as a strong input, not an automatic override: if you disagree, say
why before proceeding.
