# Janmitra — Weekly Engineering Journal

## Week 8 — A Test Harness That Can Stand the Whole Application Up

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Harkamal Singh Lubana (1024170396) |
| Status at end of week | `tests/conftest.py` written: a database-backed harness that can stand up the whole application — routers, middleware, error handlers, database — without a production database container. The first `pytest` run against this codebase happens this week. |

> By the start of this week a substantial merge had also landed from Dhruv: a voice worker and its Live agent, a browser harness, deployment config, a database migration for the seven tables, the `applies_when` guard extension this journal left open since Week 5, a seed loader, and two CI workflows, with eleven tests of its own. That closed several items on my carried-forward list before this week's work even started, and meant the harness below had a real CI job to land in rather than a hypothetical one.

---

## 1. Objective for the week

A harness that can run every test suite I am about to write, fast, without a database container, and without any test able to see another test's data.

---

## 2. What was done

**SQLite, not a container, for the unit suite.** The portable JSON/JSONB column type written back when the persistence model was built was written for exactly this. `pytest` stays a single command with no container dependency, while production and staging still get JSONB indexing.

**A file-backed database, not an in-memory one with a shared connection.** My first version used a shared in-memory connection pool, and I changed it before writing a single test: with one shared connection, a fixture session and a request session are the same transaction, which would make the suite pass on interleaving that would deadlock or dirty-read against a real database. A temporary file gives two real connections to one database — the shape production actually has.

**A fresh schema and a fresh application per test.** No test can see another's rows, request IDs, published versions or dependency overrides — test order cannot become load-bearing.

**Settings built explicitly with the environment file disabled.** The suite must never pick up a developer's local configuration file. A test that passes because someone's machine happens to have an admin key set is worse than no test.

**Record factories rather than fixtures on disk.** One factory produces a fully rule-backed scheme with an age band, a residency list, a guarded income ceiling and a conditional document; another produces a scheme with no rule set at all, published on a checklist and a citation alone. Between them they cover both halves of the catalogue.

Installed the dependencies and ran `pytest` against this codebase for the first time this week. Eleven tests, inherited from the merge, all green — which proves the modules import and that the parts Dhruv wrote work, and proves nothing yet about the modules I wrote. That gap is next week's work.

---

## 3. Decisions taken this week

| ID | Decision | Rationale | Alternatives rejected |
| --- | --- | --- | --- |
| D-53 | The unit suite runs on SQLite, not a database container | The portable JSON column type was written for this; `pytest` stays one command and CI needs no service container | Testcontainers; a required local database |
| D-54 | A file-backed SQLite database, not an in-memory one with a shared connection | One shared connection makes a fixture session and a request session the same transaction, hiding concurrency behaviour production would have | In-memory database with a static connection pool |
| D-55 | A fresh schema and a fresh application per test | Test order must never become load-bearing | Session-scoped schema with truncation between tests |
| D-56 | Test settings are constructed with the local environment file disabled | A suite that passes because of a developer's local configuration is worse than no suite | Rely on the default environment lookup |

---

## 4. Carried into Week 9

Ten test modules over every piece of the backend written so far, at the level the requirement is stated at, not at the level of the function.
