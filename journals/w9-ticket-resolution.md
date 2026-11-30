# Janmitra — Weekly Engineering Journal

## Week 9 — The Voice Worker, and Bringing the Frontend Into the Shared Repository

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Dhruv Srivastava (1024170394) |
| Status at end of week | The LiveKit Agents worker and its Gemini Live agent exist. Paras's browser harness, built separately, is merged into the shared repository alongside it for the first time. |

---

## 1. Objective for the week

Everything built since the scaffold has been backend logic with no voice leg attached, by deliberate choice — tools before voice. This week was voice: the worker that actually answers a call and speaks through the Gemini Live model, plumbed into LiveKit.

---

## 2. What was done

Built the LiveKit Agents worker and the Gemini Live agent running inside it — the piece that joins a room, listens, and calls the backend's tool endpoints the way a citizen's spoken request actually would, rather than through a test client. This is the first code in the whole project that has ever touched a real room session.

Paras had been building the browser harness — the Next.js page, the `VoiceCall` component, the LiveKit session wiring, the token route — independently over the previous weeks. This week I merged that work into the shared repository for the first time alongside the voice worker, so the two sides of the same call — the browser participant and the agent that answers it — exist in one place together for the first time. Getting both halves correctly wired to the same LiveKit project and agent name took some back-and-forth, but nothing here rises to the level of a recorded defect; it was ordinary first-integration friction.

---

## 3. Carried into Week 10

Deployment foundations — a database and the API running together under Docker Compose — and the two gaps left open from Harkamal's side of the backend: the Alembic migration, and the `applies_when` guard extension the eligibility evaluator has been missing since early on.
