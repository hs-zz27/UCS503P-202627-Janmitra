# Janmitra — Weekly Engineering Journal

## Week 8 — Researching a Phone-Call-Style Redesign

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Paras (1024170395) |
| Status at end of week | No code change. Notes gathered on common phone-call-screen conventions as the starting point for a later redesign of the three-panel harness into something that looks and feels like an actual call. |

---

## 1. Objective for the week

The three-panel harness has always been described, correctly, as a development and test interface rather than the final citizen channel — but it still does not read as a *phone call*, which is what the product is actually trying to feel like. This week was research, not implementation: understanding what makes a call screen read as a call screen before trying to build one.

---

## 2. What was done

Looked at common call-screen conventions — how caller identity and status are usually placed, how in-call controls are typically grouped, how a live-captions overlay is usually presented — and took informal notes on which of those would actually transfer well onto the existing `VoiceCall` session logic without having to touch the call logic itself. No implementation this week; the point was to have a clear direction before starting to build, rather than redesigning the layout live against the real component.

---

## 3. Carried into Week 9

Checking whether the backend's recent retrieval changes affect anything the frontend needs to display, before starting the redesign itself.
