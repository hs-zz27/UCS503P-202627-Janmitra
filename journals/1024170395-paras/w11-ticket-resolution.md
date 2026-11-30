# Janmitra — Weekly Engineering Journal

## Week 11 — Redesigning the Voice Harness as a Phone-Call Screen

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Paras (1024170395) |
| Status at end of week | The three-panel harness replaced with a single phone-call-style screen built on the previous week's layout. Opened and merged as a pull request. |

---

## 1. Objective for the week

Build the redesign against the layout worked out the previous week, and get it reviewed and merged rather than leaving it on a branch.

---

## 2. What was done

Redesigned the voice harness as a phone-call screen: caller identity and status high on the screen, the call controls consolidated into one cluster instead of spread across three side-by-side panels, and the interaction restructured to read as an actual call rather than a development console. The underlying session logic — the LiveKit connection, the microphone control, the timer, the error state — is unchanged underneath the new presentation, exactly as planned; this was a UI restructure over existing, already-tested logic, not a rewrite of it.

Opened the change as a pull request on its own branch rather than committing it straight to the main line, and merged it once it was reviewed.

---

## 3. Carried into Week 12

Checking the new call-screen layout across different devices and screen sizes, the same way the three-panel layout was checked before it.
