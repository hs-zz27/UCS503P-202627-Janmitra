# Janmitra — Weekly Engineering Journal

## Week 6 — The Model Adapter Interface and the Mock Adapter

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Dhruv Srivastava (1024170394) |
| Status at end of week | The model adapter's abstract interface and a fully deterministic mock implementation exist. Nothing executed yet. |

---

## 1. Objective for the week

Give the project its central invariant in code: model output that does not fit a schema never reaches a backend tool. This week was the interface that guarantees that, and the mock implementation everything else will be tested against before a real model is ever called.

---

## 2. What was done

An abstract base with three methods — `extract_intent`, `summarize_issue`, `draft_service_record` — each returning a validated Pydantic model. That return type is the whole enforcement mechanism: output that does not fit the schema raises and never reaches a tool. There is no path from raw provider text into a database row. `Intent` carries the action, an optional category, the query, any eligibility answers the citizen volunteered, a confidence score, a flag for wanting a human, and the detected language — the confidence and the flag are *inputs* to the deterministic trigger function from Week 5, never the trigger itself; the model reports what it observed and the backend decides. I scoped the adapter explicitly in its own documentation as covering only the text and structured-extraction calls the backend makes — the realtime speech leg does not pass through this interface at all, which is worth stating before someone goes looking for the voice pipeline in this file.

The mock adapter's important property is determinism, including its failures. Failure injection hashes the input and compares against a configured rate, so the same call fails on every run — random failure, even seeded, drifts as soon as call ordering changes under concurrency, and a load test whose failures move between runs cannot support a before/after comparison. Intent extraction is keyword-driven across English and romanised Hindi hints per category, plus phrases indicating a citizen wants a person; confidence is derived from how much of the utterance the mock actually recognised, so a vague request deterministically lands below the handoff threshold — which is what lets the low-confidence trigger be tested without a real model. Latency is injectable too, so a future load rig can model a slow provider without paying for one.

---

## 3. Decisions taken this week

| ID | Decision | Rationale | Alternatives rejected |
| --- | --- | --- | --- |
| D-46 | Every model adapter method returns a validated Pydantic model | The project's central invariant, in code: unvalidated model output never reaches a tool | Return raw dicts and validate at the call site |
| D-47 | Mock failure injection is hash-derived, not random | A load test must be reproducible to support a before/after claim | Random failure with a seed |

---

## 4. Carried into Week 7

The failure adapter and the real Gemini adapter behind the same interface, plus access control for the three seeded roles.
