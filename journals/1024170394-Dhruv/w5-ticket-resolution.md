# Janmitra — Weekly Engineering Journal

## Week 5 — The Handoff Service and the Audit Writer

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Dhruv Srivastava (1024170394) |
| Status at end of week | The handoff trigger rules and queue state machine written. One audit writer serving the whole backend. Still nothing executed — no migration, no fixtures, no tests. |

---

## 1. Objective for the week

Finish the four service modules around the evaluator with the two that decide when a citizen needs a person, and the one that makes every important action independently checkable afterward.

---

## 2. What was done

**Handoff.** One function, `decide_trigger`, takes the settings and the observed signals and returns a trigger or nothing. The order is deliberate: the citizen asking for a person outranks everything else — if someone asks for a human they get a human, regardless of how confident the agent was; then repeated tool failures at or above a configured streak length; then out-of-scope as reported by the agent; then no match from discovery; then confidence below a configured floor. Returning nothing is a real outcome, not an edge case — it means the agent should keep helping. `create` accepts a null name and a null phone; a citizen who will not give a number still gets queued with category and conversation context, which is the Week 1 decision to keep contact information optional becoming code. `update_status` checks an explicit transition table — new may go to contacted or straight to resolved, contacted may go to resolved, resolved goes nowhere — and an invalid transition raises rather than silently succeeding, because a resolved case quietly reopening is a data-integrity bug no operator would ever spot.

**Audit.** One `record` function that writes an audit row carrying the current request ID and, in the same call, emits a structured log line with the same fields — two sinks, one call site, so a critical action can never be in the log but not the table.

I did not start the ingestion module this week; it depends on the review screen and is scheduled later. Nothing I have written since the scaffold has been executed — no migration, no fixtures, no tests, and the database layer has never opened a connection.

---

## 3. Decisions taken this week

| ID | Decision | Rationale | Alternatives rejected |
| --- | --- | --- | --- |
| D-39 | All four handoff triggers live in one function, ordered so an explicit request wins | One place to test, one place to change, and the citizen's own words outrank our inference | Trigger checks spread across call sites |
| D-40 | The handoff state machine rejects invalid transitions in code | A resolved case silently reopening is a data-integrity bug an operator would never notice | Trust the dashboard to send valid transitions |

---

## 4. Carried into Week 6

The model adapter the voice agent and every tool endpoint will sit behind.
