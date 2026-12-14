# Example — finding online events

This fictional example follows a feature from an interview to a Plane draft.

## Interview

**Volunteer** — I want people to find online events.

**Assistant** — Who needs this first? I’d start with visitors browsing the
public event list so they can decide whether to attend before signing in.

**Volunteer** — Yes, anyone visiting the website.

**Assistant** — Should hybrid events count? I’d include them when remote
attendance is explicitly available.

**Volunteer** — Yes. Leave anything with unknown attendance details out of
the filtered list. I also want to share the results.

**Assistant** — Should sharing preserve the filter or a snapshot of today’s
events? I recommend the filter so recipients see up-to-date events.

**Volunteer** — Preserve the filter. No saved preferences.

## Agreed specification

Visitors currently open individual events to check attendance options.
Success means a visitor can find remotely accessible events directly from
the list and share that view. In this example the list already receives
attendance details. The website owns the interaction.

- **AC1** — With online, hybrid, in-person and unknown fixtures, enabling
  the filter shows only online and hybrid. Clearing it restores all four.
- **AC2** — With no eligible events, show an empty state with a clear action.
- **AC3** — Opening a shared filtered link in a fresh browser restores the
  filter using current data. A plain link shows all events.

The default stays unfiltered. Preserve the existing loading error message.
Exclude saved preferences, native apps and event data changes. There are
no remaining blocking decisions in this example.

## Proposed MLAI_TECH module — Find online events

Group the two outcomes below. A and B are planning labels only.

### A · [Feature] Filter events by remote attendance

**Problem and story** — As a visitor, I want to see which events I can
attend remotely without opening each event.

**Scope and design** — Add a website filter using existing attendance
details. Include the empty state. Leave URL sharing to B.

**Acceptance and validation**

- [ ] AC1 passes with the four fixtures, including after clearing.
- [ ] AC2 passes with only an in-person fixture, and clearing restores it.

**Dependencies** — None. Demonstrate on the website before adding sharing.

### B · [Feature] Share a filtered event list

**Problem and story** — As a visitor, I want to send a link so another
person can see current online options without repeating my search.

**Scope and design** — Reflect the filter in the website URL. Exclude
account preferences and snapshots.

**Acceptance and validation**

- [ ] AC3 passes in a fresh browser after a new online fixture is added.
- [ ] Clearing the filter removes its URL setting and reload shows all events.

**Blocked by A** — The URL needs a working filter to restore. Link A when
its Plane URL is known. Both tickets refer to the agreed specification above.
