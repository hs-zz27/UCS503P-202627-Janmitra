# Janmitra — Weekly Engineering Journal

## Week 5 — Journal Catch-Up and the First Test Against a Real Backend

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Paras (1024170395) |
| Status at end of week | Weeks 2–4 journal entries written up and committed. First manual check of the browser harness against a running backend, now that one exists. |

---

## 1. Objective for the week

A lighter week by design: the frontend itself did not need new feature work, so the real task was catching up the written record of the last three weeks, and giving the harness its first real test against an actual backend rather than against nothing.

---

## 2. What was done

Wrote up and committed the Week 2, Week 3 and Week 4 journal entries — the frontend planning, the `VoiceCall` implementation, and the integration-testing pass — which had fallen behind the actual work while that work was happening.

With the backend's tool endpoints now existing for the first time, ran the browser harness against them manually rather than only against the LiveKit session in isolation. No code change came out of this — the frontend's separation from backend logic meant there was nothing for it to react to yet — but it was the first time the two sides of the project had been run side by side at all.

---

## 3. Carried into Week 6

Re-checking the frontend once the voice worker and Gemini Live agent land, and a pass over accessibility now that the interface is stable.
