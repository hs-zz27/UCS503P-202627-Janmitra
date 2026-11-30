# Janmitra — Weekly Engineering Journal

## Week 11 — Consolidation and Review

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Harkamal Singh Lubana (1024170396) |
| Status at end of week | A small piece of error-handling duplication consolidated. Dhruv's voice-pipeline and RAG-retrieval improvements, and his test-suite merge, reviewed from the backend side. No regressions found. |

---

## 1. Objective for the week

A lighter week by design — no new feature. Close out a small piece of debt flagged earlier, and review what landed from the rest of the team now that tests exist to confirm nothing moves underneath them.

---

## 2. What was done

Consolidated the duplicated "not found" handling: some tool endpoints had been translating a missing service into a response themselves while the global domain-error registry also mapped the same exception — two places to change for one behaviour. With the test suite in place, this was safe to collapse into the registry alone, and the full suite confirmed no status code moved in the process.

Reviewed Dhruv's recent changes to the voice agent and its retrieval behaviour, and the test-suite merge that came with them, from the backend-logic side — checking that nothing in the eligibility or catalogue modules needed to change to support either. Nothing did; both landed cleanly against the module boundaries fixed back when the backend was first scaffolded.

---

## 3. Carried into Week 12

Nothing scheduled yet from my own queue; the next real work is reactive, driven by whatever a fuller run of the stack turns up.
