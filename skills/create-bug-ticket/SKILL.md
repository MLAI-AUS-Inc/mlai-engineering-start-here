---
name: create-bug-ticket
description: Draft or explicitly publish an MLAI_TECH Plane bug or investigation ticket from symptoms, evidence or a diagnosis.
---

# Record a defect

Read the [shared rules](../../SKILLS.md#shared-rules) before acting.
Use the [bug ticket](../../templates/bug-ticket.md). Check for the same
symptom in the same environment, including recently resolved issues.
Link related reports and identify a regression where evidence supports it.

Title the ticket after the failing behaviour. Give a second volunteer
enough detail to reproduce it with safe data. Label reported and observed
results separately. Include evidence for any claimed mechanism.

If the cause is unknown, keep the report useful. Mark it as an investigation,
describe the next discriminating check and define completion as a verified
reproduction or documented findings and a next decision. Avoid promising
a fix in that scope. For a fix ticket, specify a regression test that fails
before the change and passes afterwards, plus a control that stays green.

Return the completed Markdown or, when explicitly requested, save it in
Plane and verify the title, description and link. Preserve unknowns.
