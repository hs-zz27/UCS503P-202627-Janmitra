# Janmitra — Weekly Engineering Journal

## Week 10 — Deployment Foundations, the Migration, and the Guard Extension

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Dhruv Srivastava (1024170394) |
| Status at end of week | Docker Compose brings up the database and the API together. The schema has a real migration for the first time. The eligibility evaluator can express a rule that only applies above a conditional threshold. |

---

## 1. Objective for the week

Close two gaps the backend had been carrying since early in the build, now that there is a voice leg and a frontend worth running the whole stack for: a real, versioned database migration, and the `applies_when` guard extension the evaluator has needed since the first attempt to encode the flagship scheme's real rules.

---

## 2. What was done

Wrote `docker-compose.yml` bringing up Postgres and the API together, as the basis for any future replica-count comparison. Wrote the Alembic migration for all seven tables — the first time this schema has existed anywhere as a versioned, applyable migration rather than only as SQLAlchemy models.

Implemented the `applies_when` guard extension to the eligibility evaluator: each condition can now carry an optional list of guard comparisons, all of which must hold for the condition to apply at all. If a guard is false, the condition is neutral — skipped in an all-of group, ignored in an any-of group, skipped in a none-of group. If a guard is unknown, the condition itself is unknown, and it is the *guard's* question that gets asked next, not the condition's. This closes the gap that had kept the flagship scheme from being claimed as fully encoded since it was first specified.

---

## 3. Decisions taken this week

| ID | Decision | Rationale | Alternatives rejected |
| --- | --- | --- | --- |
| D-41 | Conditions gain an `applies_when` guard list, now implemented | Real official rules are conditional on other answers; the flat model alone cannot express them | Derived question computed by the model; nested boolean expression tree |

---

## 4. Carried into Week 11

A seed loader for the first real catalogue data, and the CI pipeline that has been deferred through every week of backend work so far.
