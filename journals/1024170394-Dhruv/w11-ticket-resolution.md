# Janmitra — Weekly Engineering Journal

## Week 11 — The Seed Loader and CI, Finally

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Dhruv Srivastava (1024170394) |
| Status at end of week | A seed command exists that refuses to publish anything not marked reviewed. Two GitHub Actions workflows run lint and tests on every push, for the first time since the backend was scaffolded. |

---

## 1. Objective for the week

Close the last two items that had been deferred since the earliest backend weeks: a real way to load catalogue data in, and a CI pipeline that actually runs something.

---

## 2. What was done

Wrote the `janmitra-seed` command: it loads catalogue records from disk, validates each one against the canonical schema, and refuses — by name, before touching the database — to publish any record that is not explicitly confirmed as reviewed. A dry-run mode lets a reviewer see what would be published without writing anything.

Wrote two GitHub Actions workflows — one for the backend, one for the frontend — that install dependencies, run the linter and the test suite on every push. Eleven tests came with this week's work: the evaluator's guard extension, two publication and handoff cases, and the voice worker's HTTP client. This is the first CI job this project has had since the build plan asked for one in Week 2, and it closes a risk that had been carried open, deferred, for most of the backend's history.

---

## 3. Decisions taken this week

| ID | Decision | Rationale | Alternatives rejected |
| --- | --- | --- | --- |
| D-50 | The seed loader refuses to publish any record not explicitly marked reviewed | The catalogue is described as human-reviewed; the loader has to be the thing that enforces that, not a convention | Trust whoever runs the command |

---

## 4. Carried into Week 12

Improving the voice agent's retrieval behaviour now that it has something real to retrieve from, and fixing a defect Harkamal's test suite found and deliberately left open.
