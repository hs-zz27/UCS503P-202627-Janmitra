# Janmitra — Weekly Engineering Journal

## Week 12 — Improving the Voice Agent, and Fixing the Tool-Failure Defect

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Dhruv Srivastava (1024170394) |
| Status at end of week | The Gemini voice agent's retrieval over pending catalogue references improved. The tool-failure handoff defect from Harkamal's verification pass is fixed; the three tests that documented it now pass for real instead of being marked as expected failures. |

---

## 1. Objective for the week

Two things, picked up from two different places: make the voice agent's retrieval behaviour better now that it has a real catalogue to search, and close out a defect that had been sitting open, deliberately, since the backend's first full test run.

---

## 2. What was done

Improved the Gemini voice agent's handling of catalogue gaps — when a citizen asks about something the published catalogue does not cover, the agent now surfaces compact, clearly source-labelled pending reference material instead of either going silent or answering as if it were a verified fact. Added tests covering this path and updated the project documentation to describe it accurately, including the explicit boundary that pending reference material is explained by the live model directly and never treated as something the deterministic eligibility engine can act on.

Separately: picked up the tool-failure handoff defect that Harkamal's verification pass had found and documented with strict expected-failure markers rather than leaving unfixed. The root cause was a transaction-boundary problem — three call sites in the tool endpoints incremented a failure counter and then raised an HTTP error, and the database session rolled back the whole request on any exception, silently discarding the increment along with it. The fix moves the counter write to where the request's outcome is already known, outside the transaction that gets rolled back, so a real failure survives the request that recorded it. All three previously-expected-to-fail tests now pass for real, and the markers come out with it rather than being left in place to mask a fix that already landed.

---

## 3. Problem faced and fix

**What broke:** the deterministic handoff trigger for "the agent cannot keep parsing this citizen's answers" could never actually fire through the API, because the per-request counter that was supposed to detect it never survived the very request that incremented it.

**Why:** the counter write and the error response that followed it were on opposite sides of the same database rollback. Anything that raises inside that request undoes anything written during it, including a write that was never meant to be undone.

**Fix:** record the failure after the request's outcome is settled rather than inside the same transaction the error rolls back. This was deliberately deferred by whoever found it, rather than patched inline inside a shared dependency without review — and it is exactly the kind of fix that is safe to make confidently now, with a full test suite already in place to prove nothing else moved when it changed.

---

## 4. Carried into Week 13

Merging this week's changes back into the main line, where they land alongside a parallel test suite someone else has been extending at the same time.
