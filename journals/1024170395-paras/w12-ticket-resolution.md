# Janmitra — Weekly Engineering Journal

## Week 12 — Testing the Call-Screen Redesign, and Planning the Next One

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Paras (1024170395) |
| Status at end of week | The phone-call screen checked across devices and screen sizes with no defects found. Started looking at a more literal device-shaped redesign — an actual phone frame rather than a full-width screen. |

---

## 1. Objective for the week

Give the new call screen the same scrutiny the three-panel layout got before it, and start scoping a further step: making the screen look like it is actually inside a phone rather than simply call-styled on a full browser window.

---

## 2. What was done

Checked the redesigned call screen on a phone-sized viewport, a tablet-sized one, and a full desktop width, confirming the consolidated control cluster and the caller-identity area scale sensibly rather than just the three-panel layout's old breakpoints being reused unchanged. No defects found.

Started looking at what it would take to go further — rendering the call inside an actual device frame, with a notch, a status bar and a fixed aspect ratio, rather than a call-styled layout that still fills whatever window it is given. Noted the concrete constraints a frame like that would need: a fixed design width and height, corner radii, and a way to scale the whole device as one unit on short or narrow viewports rather than reflowing its internals.

---

## 3. Carried into Week 13

Building the device-frame redesign — an iPhone-style in-call screen — against those constraints.
