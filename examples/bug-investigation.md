# Example — clearing an event filter

This fictional walkthrough uses a local event list with two fixtures.
The volunteer first searches MLAI_TECH for “clear filter” and “city reset”.
They find no matching work and investigate without editing the service.

## Investigation

A visitor says clearing Melbourne still hides Sydney. Is the event missing
from the response, or is the browser filtering a complete response?

| Check | Observation |
| --- | --- |
| Open the unfiltered list | Melbourne and Sydney appear |
| Select Melbourne and clear it | The control resets but only Melbourne appears |
| Inspect the fixture and current filter state | Both records are present and the active city still reads Melbourne |
| Replay the same render with only the city state cleared | Both records appear |

The comparison rules out missing data in this fixture. Inspecting the clear
handler shows it resets the label while retaining the city used by the list.
Without that evidence, the volunteer would record a suspected cause and
request a trace of the state before and after clearing.

## Plane draft

### [Bug] Clearing the city filter leaves events hidden

**Impact and environment** — Visitors using the website event list miss
events in other cities. Reproduced locally with two fixtures.

**Reproduction** — Open the list, choose Melbourne, then clear the city.

**Expected** — Both events reappear. **Actual** — Only Melbourne remains.

**Evidence and root cause** — Confirmed in the example. The clear handler
resets the label but retains the city predicate. The same data renders
correctly when the predicate is removed.

**Proposed fix** — Clear the active city along with the displayed selection.

**Acceptance criteria**

- [ ] Clearing Melbourne restores both cities.
- [ ] Selecting Melbourne alone still excludes Sydney.

**Validation plan** — After the ticket exists, add a regression test that
selects and clears the city. Confirm the reset assertion fails first, then
passes with the fix. Repeat the flow manually.

**Links** — [Website repository](https://github.com/MLAI-AUS-Inc/mlai-au).
Add the actual PR link when available.
