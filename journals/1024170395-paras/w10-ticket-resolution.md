# Janmitra — Weekly Engineering Journal

## Week 10 — Laying Out the Phone-Call Screen Before Building It

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Paras (1024170395) |
| Status at end of week | A concrete layout for the phone-call redesign worked out against the existing `VoiceCall` session logic, ready to implement. No code change yet. |

---

## 1. Objective for the week

Turn the previous research into an actual, concrete layout — where the caller name and status sit, how the controls are grouped, where captions appear — checked against the real session logic the component already has, so implementation the following week is building to a plan rather than improvising against the component live.

---

## 2. What was done

Worked out the layout: caller name and call status placed high on the screen, the existing controls (microphone, connection state, voice activity) regrouped into a single control cluster rather than spread across three panels, and a space reserved for a live-captions-style overlay. Checked this against what `VoiceCall.tsx` already exposes — connection state, agent state, microphone control, timer, error state — confirming the redesign is a presentation change over the same session logic and does not require touching the LiveKit wiring, the token route, or the call-control functions themselves.

---

## 3. Carried into Week 11

Building the redesign against this layout.
