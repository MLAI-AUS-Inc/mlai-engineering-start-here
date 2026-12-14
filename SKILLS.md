# MLAI engineering skills

Start with the problem you have. Each skill is a short set of instructions
you can follow yourself or give to a coding assistant.

| I want to… | Use | What you get |
| --- | --- | --- |
| Understand broken behaviour | [diagnose-bug](skills/diagnose-bug/SKILL.md) | Reproduction, evidence and root cause or next experiment |
| Record a defect | [create-bug-ticket](skills/create-bug-ticket/SKILL.md) | A bug or investigation ticket |
| Work through a rough idea | [grill-me](skills/grill-me/SKILL.md) | One decision at a time, with recommendations |
| Capture a design | [write-spec](skills/write-spec/SKILL.md) | Agreed scope, open questions and success criteria |
| Describe one improvement | [create-feature-ticket](skills/create-feature-ticket/SKILL.md) | One testable outcome |
| Plan a larger project | [spec-to-tickets](skills/spec-to-tickets/SKILL.md) | A Plane module plan with dependencies |
| Check a change against a ticket | [review-code](skills/review-code/SKILL.md) | Findings, evidence and test gaps |
| Request human review | [open-pr](skills/open-pr/SKILL.md) | A PR draft or link and a Slack draft |

## Try it

Open the full guide repository alongside the service checkout in Codex,
Claude Code or another assistant that can read Markdown. Give it the path to
the skill. Keep the directory structure intact so shared links resolve.
This method needs no installation or automatic skill discovery.

> Read `skills/diagnose-bug/SKILL.md` in the engineering guide and follow it.
> Clearing the event filter still shows only Melbourne events. Investigate
> without editing files, then draft a bug ticket.

> Follow `skills/grill-me/SKILL.md` in the guide. I want visitors to find
> online events. Ask one question at a time before drafting a spec.

Without an assistant, copy a [bug](templates/bug-ticket.md) or
[feature](templates/feature-ticket.md) template into Plane. For larger ideas
start with the [specification](templates/specification.md). Use the
[PR template](templates/pull-request.md) when ready for review.

## Shared rules

- Follow [AGENTS.md](AGENTS.md), the [system map](SYSTEM_MAP.md) and the
  [engineering workflow](ENGINEERING_WORKFLOW.md). Read the owning checkout’s
  instructions before running commands. Keep investigation read-only before
  a ticket exists. Find or create the Plane ticket before implementation.
- Never create, run or apply a database migration without explicit approval
  for that specific migration. Check for indirect migrations in tests and setup.
  Remove credentials, personal data and private payloads from evidence.
- Draft by default. Only perform external actions explicitly requested by
  the user. Permission to publish a ticket, push code, open a PR or send a
  message applies only to the requested actions. If access is missing,
  return copyable Markdown and state what remains unpublished.
- For Plane, use the volunteer’s configured connection. Confirm the workspace
  and exact **MLAI_TECH** project. Search by symptom or outcome and inspect
  likely matches before creating anything. Offline, mark the search pending
  and return a draft. Reuse matching work. Preserve
  existing discussion and scope. Report uncertain matches for a decision.
- After a write, verify the saved record and return its real link. On an
  ambiguous response, check what landed before retrying. Stop if uncertain.
  Never invent identifiers, completed checks or approval.

## Worked examples

- [A filter that won’t clear](examples/bug-investigation.md) follows a defect
  from reproduction to a regression check.
- [Finding online events](examples/feature-development.md) follows a short
  interview through a specification to related tickets.

These MLAI workflows draw on Matt Pocock’s [engineering skills](https://github.com/mattpocock/skills),
particularly [diagnosing bugs](https://github.com/mattpocock/skills/tree/main/skills/engineering/diagnosing-bugs),
[grill me](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me)
and [turning plans into tickets](https://github.com/mattpocock/skills/tree/main/skills/engineering/to-tickets).
