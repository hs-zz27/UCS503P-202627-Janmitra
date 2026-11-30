# Janmitra — Weekly Engineering Journal

## Week 6 — Accessibility Pass and Re-Testing Against the Voice Worker

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Paras (1024170395) |
| Status at end of week | Accessible labels and roles on the call controls reviewed and confirmed. The browser harness re-tested against the newly landed LiveKit voice worker and Gemini Live agent. |

---

## 1. Objective for the week

Now that a real voice worker exists on the other end of the call for the first time, re-test the harness against it rather than against a bare LiveKit room, and give the interface a dedicated accessibility pass rather than relying on whatever fell out of building it.

---

## 2. What was done

Went through the call, microphone and error-alert controls checking accessible labels and roles — the microphone button's label changing correctly between muted and unmuted states, the error message carrying an alert role so a failure is announced rather than only shown, and the reduced-motion handling on the voice-activity animation still behaving correctly after the recent merge brought the voice worker and the browser harness into the repository together for the first time.

Re-ran the full call workflow against the real agent rather than a bare room: connect, speak, listen for a response. No frontend change was needed — the harness's job was always to be a faithful participant in the LiveKit room regardless of what answers the call, and that held.

---

## 3. Carried into Week 7

Checking the interface across a couple of different browsers and screen sizes now that there is a CI job that will catch a regression if one slips in.
