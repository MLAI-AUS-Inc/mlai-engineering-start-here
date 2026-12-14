---
name: spec-to-tickets
description: Break an agreed MLAI specification into independently demonstrable Plane tickets, mapping acceptance criteria and blocking dependencies.
---

# Plan a module

Read the [shared rules](../../SKILLS.md#shared-rules) before acting.
1. Check the spec for open decisions. Keep affected work in draft until
   resolved. When online with access, check MLAI_TECH for existing modules
   and tickets. Otherwise mark the duplicate check pending.
2. Start with the smallest complete user journey across all necessary layers.
   Separate subsequent capabilities when each can be demonstrated. Avoid
   standalone API and UI tickets that cannot be checked independently.
3. Draft each item using the [feature template](../../templates/feature-ticket.md)
   or [bug template](../../templates/bug-ticket.md). Assign temporary labels
   A, B, C. List blockers with reasons. Check for cycles, duplicate outcomes
   and missing acceptance criteria. Show which ticket verifies each criterion.
4. Return a proposed module name, objective, exclusions, ordered tickets
   and parallel work. For one outcome return one ticket without a module.
5. Only publish the requested records. Reuse the agreed module or create
   it inside MLAI_TECH if authorised. Save prerequisites first, associate
   tickets with the module and replace local labels with verified links.
   Use native blocking relationships when supported and authorised, otherwise
   record links in the description. Verify membership and dependencies.
   On partial failure report saved links, pending items and uncertain writes.
