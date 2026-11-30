# Janmitra — Weekly Engineering Journal

## Week 13 — An iPhone X In-Call Screen, and Closing Out

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Paras (1024170395) |
| Status at end of week | The call screen redesigned again, this time as a single device frame — an iPhone X running an iOS-style in-call screen. Opened and merged as a pull request. Call logic, accessibility attributes, the voice-events wiring and the token route all verified unchanged underneath it. |

---

## 1. Objective for the week

Build the device-frame redesign scoped the previous week, verify nothing underneath the presentation moved while building it, and use whatever remains of the term for review rather than further frontend changes.

---

## 2. What was done

Replaced the phone-call-style screen from two weeks ago with a single iPhone X frame — 375×812, 44-point corner radii, a notch, a split status bar — running an iOS-style in-call screen: caller name and status placed high, a 3×2 grid of translucent controls (mute, speaker, captions, volume down, a volume meter, volume up), one green-or-red call button, and an iOS-style live-captions overlay inside the phone showing the last eight lines of the conversation. The whole device scales as one unit on short or narrow viewports rather than letting its internal grid reflow, which is what makes it read as a real screen rather than a responsive card.

Verified explicitly, rather than assumed, that none of this touched anything underneath the presentation layer: the call logic, the accessibility attributes on the controls, the voice-events wiring, and the LiveKit token route are all unchanged. Opened the change as its own pull request on a separate branch and merged it once reviewed.

---

## 3. Closing note

This is the last entry in this set. Between the three-panel harness, the phone-call redesign and this device-frame redesign, the frontend has gone through three distinct presentation layers over the same underlying `VoiceCall` session logic, which has not needed to change since it was first built — which is roughly the proof that the frontend/backend and presentation/logic boundaries drawn at the very start of this project held for the whole term. What is left is reviewing the final report and whatever last polish the rest of the team does before submission.
