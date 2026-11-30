# Janmitra — Weekly Engineering Journal

## Week 4 — Frontend Integration, Testing and UI Refinement

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Paras (1024170395) |
| Status at end of week | The voice harness tested as a complete workflow rather than as individual controls. Connection-state handling, agent-state feedback, microphone behaviour, the timer and error handling all validated. Responsive layout refined. |

---

## 1. Objective for the week

Move the frontend from basic implementation towards a stable, testable interaction: start a session, connect to the room, show connection state, show the agent's activity, mute/unmute, end cleanly, reset state, surface errors, and stay usable on smaller screens.

---

## 2. What was done

Tested the complete call lifecycle — Ready → Connecting → Connected → active voice interaction → End Call → Ready — checking that Start and End produce correct state transitions and that Start Call cannot be triggered again while a session is already being established.

Tested the microphone control during an active session, confirming the local participant's state changes correctly and the interface reflects it, including when a microphone operation itself fails. Validated the agent-status display across Ready, Connecting, Connected, Listening, Thinking and Speaking, and checked the voice-activity animation against the actual call state so it never appears active with no call running.

Tested the call timer across the full lifecycle — starts with the session, stops when it ends, resets on a new call — and the error states for call and microphone operations, confirming the interface shows a message instead of appearing to freeze.

Reviewed the three-panel interface at different screen sizes and refined the responsive breakpoints so the central voice interface stays usable once the side panels hide on smaller screens — spacing, heading sizes, controls and the voice-activity section checked so nothing becomes crowded.

Throughout, I kept the frontend/backend separation intact: the frontend owns controls, the LiveKit connection, microphone interaction, session state, agent-state display, the timer and error feedback; the backend owns application logic and secure token generation.

---

## 3. Decisions taken this week

| ID | Decision | Rationale | Alternatives rejected |
| --- | --- | --- | --- |
| F-14 | Test the complete call lifecycle rather than individual controls only | Finds state-transition issues between components | Testing buttons independently |
| F-17 | Reset timer and microphone state between calls | Prevents stale information from previous sessions | Reusing previous session state |
| F-19 | Prioritise the central voice interface on small screens | Preserves the primary application function on mobile-sized displays | Keeping the full three-column layout on all screens |

---

## 4. Carried into Week 5

Further end-to-end testing with the complete stack once the backend's tool endpoints exist to actually talk to, and writing up the last few weeks' journal entries.
