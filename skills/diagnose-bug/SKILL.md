---
name: diagnose-bug
description: Investigate an MLAI bug or regression, reproduce the failure and test root cause hypotheses before proposing a fix.
---

# Find the cause of a defect

Read the [shared rules](../../SKILLS.md#shared-rules) before acting.
1. Pin down the expected behaviour and its source. Identify the affected
   service, version, inputs, frequency and last known good case. Separate
   reports from observations you can verify. Search for an existing ticket.
2. Find a small, safe reproduction. Compare one failing case to a passing
   control and define an observable pass/fail signal. Prefer an existing
   local fixture or trace. Record the steps and result. If blocked, specify
   the missing evidence and return an investigation draft.
3. Trace the same input across boundaries until you find the first divergence.
   For each plausible cause, predict what you would observe if it were true.
   Choose the cheapest check that distinguishes the leading explanations.
   Change one variable at a time. Record contradictory evidence too.
4. Call a cause confirmed only when evidence explains the failure and a
   controlled comparison supports the mechanism. For intermittent issues,
   include counts and uncertainty. Never infer a cause from timing alone.
5. Return the reproduction, evidence, confidence, remaining alternatives,
   smallest proposed correction and a regression check. If the cause remains
   unknown, state the next experiment. Use the [bug template](../../templates/bug-ticket.md)
   for a requested draft. Stop before implementing a fix unless requested.
