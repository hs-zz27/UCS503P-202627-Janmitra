# Janmitra — Weekly Engineering Journal

## Week 9 — Confirming the Frontend Is Unaffected by the Backend's Retrieval Changes

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Paras (1024170395) |
| Status at end of week | Confirmed that the voice agent's improved handling of catalogue gaps needed no frontend change. Reviewed the test-suite merge from a frontend-impact perspective. |

---

## 1. Objective for the week

The backend side of the team had been improving how the voice agent handles a citizen asking about something the catalogue does not cover, and had resolved a sizeable merge conflict across the test suite. Before starting the redesign work this was building toward, check whether either change touched anything the browser harness is responsible for.

---

## 2. What was done

Read through the description of the retrieval change and confirmed it is entirely a voice-agent and backend concern — the frontend's job has never been more than faithfully carrying audio between the browser and the room, and that boundary held. Also checked that the merge-conflict resolution on the backend's test suite did not touch anything under the frontend's own test files or CI workflow. Nothing to change; recorded here because confirming a boundary held is still real work, even when it produces no diff.

---

## 3. Carried into Week 10

Sketching the actual layout of the phone-call redesign before building it.
