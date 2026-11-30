# Janmitra — Weekly Engineering Journal

## Week 10 — The Prototype-Stage Report

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Harkamal Singh Lubana (1024170396) |
| Status at end of week | Prototype-stage project report written and submitted, then revised once after a review pass. |

---

## 1. Objective for the week

Write the first external-facing account of where the project actually stands, rather than where the proposal said it would be by now — the backend's structural completeness, the verification pass and the one defect it is holding open, and what is still missing before a pilot is credible.

---

## 2. What was done

Drafted the prototype-stage report covering the architecture as built, the data model and its versioning guarantees, the eligibility engine and its three-valued design, the tool surface, the test suite's scope and its explicitly-stated gaps, and the risk register as it stood. Submitted it, then came back to it after a review pass and corrected the parts that had drifted from what the test suite actually proves — the report states only what has a test behind it, nothing aspirational.

---

## 3. Carried into Week 11

Cleaning up a small piece of duplication flagged two tool-endpoint fixes ago — some handlers translate a missing service into a not-found response themselves while the global error registry also maps that same exception — and reviewing what landed from the rest of the team in the meantime.
