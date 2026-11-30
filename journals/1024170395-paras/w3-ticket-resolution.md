# Janmitra — Weekly Engineering Journal

## Week 3 — Frontend Implementation: VoiceCall Interface, LiveKit Integration and Responsive UI

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Paras (1024170395) |
| Status at end of week | The browser frontend implemented as a functional Next.js voice-call harness: `VoiceCall` connected to a LiveKit session, call and microphone controls working, connection/agent states displayed, call timer and error handling added, responsive three-panel layout styled. |

---

## 1. Objective for the week

Move the frontend from planning into an actual working browser interface — a reliable way to start and end a call, control the microphone, show connection status, and give feedback about what the voice agent is currently doing.

---

## 2. What was done

Implemented the LiveKit session inside `VoiceCall.tsx`, using LiveKit's React components and a token source created through the `/api/livekit/token` route, configured with the Janmitra agent name, a generated participant identity and the browser harness channel metadata.

Implemented Start Call (clears previous errors, resets the timer and microphone state, starts the session with microphone access enabled) and End Call (terminates the session, resets timer and microphone state), with the Start Call button disabled while connecting so repeated clicks cannot start multiple connection attempts.

Implemented microphone mute/unmute using LiveKit's local-participant microphone control, with the icon and accessible label changing with the state. Implemented the session status logic — Ready, Connecting, Connected, Listening, Thinking, Speaking — giving the user immediate feedback about what the assistant is doing.

Added a call timer that starts when the session becomes active and stops when it disconnects, formatted as minutes and seconds, and error handling around call start, call termination and microphone changes, surfaced through an alert-style message rather than failing silently.

Built the main interface as the planned three-section layout — branding and a Voice Harness indicator, session information, scheme-guidance context, a voice-activity animation, status, timer, Start/End Call, mute, connection status, and privacy/guidance information — with the styling, including a three-column desktop layout, voice animation, button states, connection indicator and responsive breakpoints for smaller screens, in the global stylesheet. A reduced-motion media query disables the voice animation for users who request it. The Next.js page itself stayed minimal, importing `VoiceCall` directly.

---

## 3. Decisions taken this week

| ID | Decision | Rationale | Alternatives rejected |
| --- | --- | --- | --- |
| F-09 | Disable Start Call while connecting | Prevents repeated connection attempts | Allowing repeated button presses |
| F-10 | Derive displayed status from LiveKit connection and agent state | Keeps the UI synchronised with the actual session | Maintaining a separately, manually controlled status |
| F-11 | Reset timer and microphone state after ending a call | Ensures a new call starts from a clean state | Preserving the previous session state |
| F-13 | Include reduced-motion support for the voice animation | Avoids unnecessary animation for users who request reduced motion | Always running the animation |

---

## 4. What I did not do

I did not implement the eligibility evaluator, catalogue logic, database models or backend service modules — those were the rest of the team's work this week.

---

## 5. Carried into Week 4

Testing the complete call lifecycle end to end and refining whatever the testing finds.
