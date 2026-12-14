---
name: review-code
description: Independently review an MLAI diff or PR for correctness, regressions and missing acceptance coverage.
---

# Review against the ticket

Read the [shared rules](../../SKILLS.md#shared-rules) before acting.
Work read-only. Identify the ticket, base branch, exact revision and owning
repository. Inspect the diff against the merge base, then read affected
callers and tests. If the ticket is missing, state the scope limitation and
review the observable change.

Map each acceptance criterion to evidence. Try a concrete counterexample
for changed defaults, empty inputs or cross-service compatibility. Run
permitted focused checks where practical. Distinguish inspected code from
executed tests. Verify automated findings before repeating them.

Return actionable findings first, ordered by impact. Include file and line,
trigger, observed or predicted consequence and a way to verify the fix.
Separate pre-existing issues, open questions and test gaps. If no defects
are found, say so and state residual risks. Leave approval and merge to
the human reviewer. Do not post comments unless explicitly requested.
