# Janmitra — Weekly Engineering Journal

## Week 2 — Frontend Planning, Interface Design and Repository Setup

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Paras (1024170395) |
| Status at end of week | Project scope and architecture finalised with the team. The frontend direction planned around a browser-based voice-call harness using Next.js and LiveKit, with the initial structure and component responsibilities identified. |

---

## 1. Objective for the week

Finalise the project scope with the team, and define how the frontend would provide a simple interface for interacting with the Janmitra voice assistant.

Since Janmitra is primarily a voice-first system, the frontend was planned as a browser-based development and testing harness rather than the final citizen-facing channel. The interface needed to keep the interaction simple, with clear call controls, connection status and feedback about the current voice session.

Concretely:

1. Understand the final project requirements and frontend responsibilities.
2. Decide the frontend technology and basic application structure.
3. Plan the browser voice-call interface around LiveKit.
4. Define the major UI elements required for starting, managing and ending a voice session.
5. Keep the frontend structure simple enough to integrate with the backend and voice agent later.

---

## 2. What was done

I reviewed the project proposal and discussed with the team how the frontend would fit into the overall architecture. The frontend would not contain the government-scheme eligibility logic or make independent decisions — its main responsibility would be the browser interface through which the voice agent could be tested.

We decided to use **Next.js** because it provides a suitable React-based structure for the interface while also allowing the server-side functionality the LiveKit token route needs. **LiveKit** was selected for the real-time voice communication between the browser and the Janmitra agent. I reviewed how the frontend would communicate with the LiveKit session and how environment variables would carry the LiveKit configuration.

I planned the interface around three main areas — a header identifying Janmitra and the voice harness, a central call area with assistant status, call timer and voice controls, and supporting side panels with session information, connection status and guidance/privacy information.

I broke the frontend into reusable responsibilities and identified a main `VoiceCall` component as the core of the browser harness, responsible for managing the LiveKit session, starting and ending calls, controlling the microphone and displaying the agent's current state. I planned visual states for Ready, Connecting, Listening, Thinking, Speaking and Connected.

I discussed with the team how the frontend would get its LiveKit session token through a server-side route rather than exposing LiveKit credentials in the browser — the frontend stays responsible for presentation and session interaction, the backend for application logic and secure configuration.

The initial Next.js frontend structure was organised under `code/frontend`, with separate `app` and `components` directories, the main page kept lightweight and loading the `VoiceCall` component.

---

## 3. Decisions taken this week

| ID | Decision | Rationale | Alternatives rejected |
| --- | --- | --- | --- |
| F-01 | Use Next.js for the browser frontend | Provides a suitable React-based structure for the voice harness | Plain HTML/JS application |
| F-02 | Use LiveKit for browser voice communication | Provides the real-time communication layer the voice agent needs | Building a custom WebRTC layer |
| F-03 | Keep the browser interface as a development/test harness | The actual citizen channel is planned around telephony/SIP | Treating the browser as the final citizen channel |
| F-04 | Keep the main voice interaction inside a reusable `VoiceCall` component | Keeps the page simple and voice-session logic isolated | Putting all logic directly inside `page.tsx` |
| F-05 | Keep LiveKit credentials server-side | Prevents sensitive API credentials from being exposed to the browser | Sending credentials directly to the client |

---

## 4. What I did not do

I did not work on the backend data model, eligibility engine or database implementation this week — those areas were handled separately by the rest of the team.

---

## 5. Carried into Week 3

Implementing the planned `VoiceCall` interface and connecting it to a real LiveKit session.
