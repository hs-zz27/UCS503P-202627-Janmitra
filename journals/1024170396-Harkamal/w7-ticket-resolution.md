# Janmitra — Weekly Engineering Journal

## Week 7 — Dashboard Routers, and an Honest Stop

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Harkamal Singh Lubana (1024170396) |
| Status at end of week | The dashboard routers exist. The backend is now structurally complete end to end — and has never been executed. No migration, no fixtures, no tests, no CI. By our own standing rule, nothing so far is done. |

---

## 1. Objective for the week

Finish the surface the admin and operator screens need, then do the thing that is harder than writing more code: stop and say plainly what state everything is actually in.

---

## 2. What was done

**Routers.** Catalogue reads are published for any role; version history and the field-level diff are restricted to admin; publication is restricted to admin and audited. The handoff queue lists and filters by status, and its detail route returns the handoff together with the conversation and its full event list — an operator calling a citizen back without that context would defeat the purpose of the handoff. The audit route is admin-only, filterable by conversation, request ID or action. Conversation routes create on call connect, append events, read, and end — ending computes and audits the TTG value.

**The honest stop.** The backend is structurally complete: canonical record, persistence, evaluator, four tool endpoints, model adapter contract, and now these routers. None of it has ever been executed. Dependencies have never been installed, the database layer has never opened a connection, there is no Alembic migration so no schema exists to connect to, no seed fixtures, no tests, no CI job. Our own standing rule is that nothing counts as done until it has a test and a place in the demo script — by that rule, none of this is done; it is written and reviewable, not verified. We considered pressing on into ingestion work and stopped instead: the further unexecuted code piles up, the larger the eventual debugging surface, and the first real import will teach us more about these assumptions than another week of typing would.

---

## 3. Decisions taken this week

| ID | Decision | Rationale | Alternatives rejected |
| --- | --- | --- | --- |
| D-51 | Role checks are a real dependency returning 401 and 403, enforced on every dashboard route | The unauthorised-action tests need something that actually refuses | Document the roles; enforce later |
| D-52 | Domain-error to HTTP mapping lives in one registry | Modules stay free of framework imports; no domain error escapes as a 500 | Try/except in each handler |

---

## 4. Carried into Week 8

Everything ahead of any new feature: a migration applied against a real database, the seed fixtures, and a test harness that can actually run this code.
