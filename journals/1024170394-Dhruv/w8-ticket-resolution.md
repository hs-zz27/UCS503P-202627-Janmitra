# Janmitra — Weekly Engineering Journal

## Week 8 — Error Mapping and the Application Factory

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Dhruv Srivastava (1024170394) |
| Status at end of week | One registry maps every domain exception to an HTTP status. The application factory wires middleware, handlers and all six routers together. Nothing I have written has been executed. |

---

## 1. Objective for the week

Make sure no domain error can ever escape as an unexplained server error, and assemble everything built so far into one runnable application — even though "runnable" still only means "imports cleanly," since nothing has been executed yet.

---

## 2. What was done

One registry maps every domain exception to a status: not-found to 404, a closed conversation or an invalid state transition to 409, an answer-validation failure to 422 with the full error list, an unavailable model to 503, invalid model output to 502. Every error body carries the request ID. The 503 case has a comment I want to keep visible: it is recoverable *by contract* — no handoff and no service record has been written when it fires. The application factory configures logging, adds the request-ID middleware, registers the handlers, and includes all six routers.

I want one mistake on the record rather than quietly fixed without comment: I let error handling end up in two places. Some tool handlers catch a missing service and raise a 404 themselves while this same global registry also maps that exception. It works, but it is two places to change, and I only noticed while writing this entry. Consolidating into the registry is deferred until tests exist that can confirm no status code moves when it happens — Harkamal picks this up later, once that test suite is written.

No CI yet either. I made the same call as before — a pipeline running zero tests is a signal that means nothing — but it has now been deferred more than once, and it is scheduled explicitly rather than left to sit, alongside the first real test suite.

---

## 3. Decisions taken this week

| ID | Decision | Rationale | Alternatives rejected |
| --- | --- | --- | --- |
| D-52 | Domain-error to HTTP mapping lives in one registry | Modules stay free of web-framework imports; no domain error escapes as an unexplained server error | Try/except in each handler |

---

## 4. Carried into Week 9

The part of the system none of this backend work has touched yet: the actual voice pipeline, and bringing the browser frontend into the shared repository for the first time.
