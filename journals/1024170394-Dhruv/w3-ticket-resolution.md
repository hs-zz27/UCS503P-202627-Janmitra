# Janmitra — Weekly Engineering Journal

## Week 3 — Configuration, Logging, and the Async Database Layer

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Dhruv Srivastava (1024170394) |
| Status at end of week | Environment-driven settings, structured logging, request-ID propagation, the async session layer, and split liveness/readiness checks all exist. Still nothing executed against a real database. |

---

## 1. Objective for the week

Put the plumbing in place that every other module will quietly depend on, before any of those modules exist: how the application reads its configuration, how it logs, how it talks to the database, and how an orchestrator decides whether it is healthy.

---

## 2. What was done

Wrote the environment-driven settings layer so every value that differs between local, staging and a future load environment comes from the environment rather than a committed file, with a documented example file as the only thing checked in.

Wrote structured JSON logging, a request-ID context variable, and the middleware that populates it — an inbound request ID is honoured and echoed back, so a request can later be followed from the voice worker, through the API, into the audit table. Liveness and readiness are two separate endpoints rather than one: a load balancer must not evict a replica because the database was briefly busy, and a staging deploy must not go green before the database is actually reachable.

Wrote the async database session layer on SQLAlchemy 2.0, including the portable JSON/JSONB column type that lets the same model run against a lightweight database in tests and a real database in production.

---

## 3. Decisions taken this week

| ID | Decision | Rationale | Alternatives rejected |
| --- | --- | --- | --- |
| D-27 | Request IDs, structured logs and the Time-to-Guidance timestamp columns exist before the first endpoint | The metric cannot be reconstructed later if it was never logged | Add observability once features work |
| D-28 | Liveness and readiness are separate endpoints | A busy database must not evict a replica; a deploy must not go green before the database is reachable | One combined health check |

---

## 4. Carried into Week 4

The catalogue and conversation services that will sit on top of this layer — the first modules that actually read and write through it.
