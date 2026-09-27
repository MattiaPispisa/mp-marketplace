---
description: Get a second opinion from the advisor (Fable) at a decision checkpoint — plan choice, repeating error, or done check. Not part of routine delegation.
---

Call the `advisor` subagent with the following context: $ARGUMENTS

Before calling, make sure the prompt you send it states explicitly which of
the three checkpoints this is (plan choice / repeating error / done check)
and includes the concrete material it needs to judge — the candidate plans,
or the failed attempts, or the original ask plus the finished result. Do not
send it a vague "what do you think" — it has no memory of this conversation.

After it answers, treat its verdict as a strong input, not an automatic
override: if you disagree, say why before proceeding.
