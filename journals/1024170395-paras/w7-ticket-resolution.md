# Janmitra — Weekly Engineering Journal

## Week 7 — Cross-Browser and Device Checks

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Paras (1024170395) |
| Status at end of week | The harness checked by hand across a couple of browsers and a few screen widths. No frontend defects found; noted as a clean baseline now that the first CI workflows exist to catch future regressions. |

---

## 1. Objective for the week

With a CI job now running on every push, this was the week to establish a manual baseline of "the frontend works correctly across browsers and screen sizes" that any future regression could be measured against.

---

## 2. What was done

Ran the full call lifecycle in more than one browser, and at several viewport widths spanning the existing breakpoints, checking that the three-panel layout collapses to the central call stage correctly, that button and status states still render as expected, and that nothing about the voice-activity animation or reduced-motion handling differs between browsers. No defects found this week — a genuinely quiet week on the frontend side, which is itself worth recording rather than padding into something it was not.

---

## 3. Carried into Week 8

Starting to think ahead to a more realistic, phone-call-style redesign of the harness, rather than more testing of the current one.
