# Janmitra — Weekly Engineering Journal

## Week 2 — Backend Stack Decision and Repository Scaffold

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Dhruv Srivastava (1024170394) |
| Status at end of week | Backend technology stack decided and the repository scaffolded around it. No persistence, no endpoint, nothing executed yet, by design. |

---

## 1. Objective for the week

Before any of the team could write feature code, the backend needed a stack and a directory layout that made the six-module design from the proposal a real, visible structure rather than only a diagram.

---

## 2. What was done

This week, after the final review of the project proposal — scope, architecture, deliverables and evaluation criteria checked and the completed version pushed to the repository — my individual contribution was to think through the backend technology stack and how its components would fit together. I proposed Python with FastAPI for the backend API, and PostgreSQL for storing scheme versions, eligibility rules, conversations, handoff requests and audit records. I also worked through a modular monolith structure for the catalogue, eligibility, ingestion, conversation, handoff and audit modules — keeping the first implementation manageable while preserving clear module boundaries we would hold ourselves to later.

For the voice workflow, I planned for the backend to integrate with LiveKit and Gemini Live: the language model would handle conversation and explanation, while validated backend tools would remain responsible for every deterministic operation — eligibility checks, record publication, handoff creation.

With that direction agreed, I scaffolded the backend under `code/backend` as a Python package and made the six proposed modules — conversation, catalogue, eligibility, ingestion, handoff, audit — actual directories rather than a diagram. Tooling fixed at the same time: FastAPI, SQLAlchemy 2.0 with async sessions, Alembic, Pydantic v2 for every schema, a settings library for configuration, a linter and a test runner. Every setting that differs between local, staging and a future load rig is read from the environment, so one image can run in all three later.

---

## 3. Decisions taken this week

| ID | Decision | Rationale | Alternatives rejected |
| --- | --- | --- | --- |
| D-19 | The submitted proposal PDF is the sole source of truth for scope | It is the document submitted and graded; a private note cannot shrink a submitted commitment | Build to the internal lean note; maintain both |
| D-12 | Modular monolith with six module directories, made real from the start | Same replicability as microservices, far lower operational cost, easier to test | Microservices; Kubernetes |

---

## 4. What I did not do

I did not touch the canonical service record or the persistence model — Harkamal owned the data shape this week. My own next task is the layer underneath the scaffold: configuration, logging and the database session itself.

---

## 5. Carried into Week 3

Environment-driven configuration, structured logging, request-ID propagation, and the async database session layer the rest of the backend will be built on.
