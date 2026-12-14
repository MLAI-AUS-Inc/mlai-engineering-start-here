---
name: write-spec
description: Turn an MLAI design discussion or interview into a reviewable specification before ticket breakdown.
---

# Write a specification

Read the [shared rules](../../SKILLS.md#shared-rules) before acting.
Use the [specification template](../../templates/specification.md). Extract
decisions from the conversation and existing work. Check repository ownership
and current behaviour. Distinguish verified facts from proposed design.

Start with a concrete user journey and the smallest release that helps.
Describe what happens on failure and what stays unchanged. For shared
interfaces identify both sides and any compatibility or sequencing needs.
Record why consequential options were accepted or rejected.

Give each outcome a stable local label such as AC1 and a reproducible
demonstration. Flag missing decisions that change scope or acceptance.
If blocked, ask the highest-impact question and mark the spec as draft.
Return the spec for review. For a single clear change, one feature ticket
can carry the spec. Reserve a module for multiple related outcomes.
