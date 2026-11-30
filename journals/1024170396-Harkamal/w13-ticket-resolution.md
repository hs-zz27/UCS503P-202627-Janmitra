# Janmitra — Weekly Engineering Journal

## Week 13 — The Landing Page, Its Tests, and Closing Out the Final Report

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Harkamal Singh Lubana (1024170396) |
| Status at end of week | A scroll-driven landing page sits in front of the call screen, its logic is covered by tests that found and fixed a real display bug, and the final report is updated — and corrected — to match. |

---

## 1. Objective for the week

Give the project a front door, document it the same way the rest of the system is documented, test the part of it that is logic rather than visuals, and bring the final report in line with what is actually true by the end of it.

---

## 2. What was done

**The landing page.** Built a scroll-driven opening screen: five concentric rings, one per scheme category, carrying the published schemes by name around the Janmitra wordmark. Scrolling flies the viewer into the rings — outer rings open faster, like a tunnel — until the innermost ring frames three short statements on why help fails to reach people and what Janmitra does, and the page then hands off into the working call screen. Scheme-name angles are solved against measured name sizes so every name stays inside the viewport and clear of the wordmark on everything from a small phone to a wide desktop monitor. Without scripting, or with reduced motion requested, the same content renders as stacked sections instead. Fonts for the language names are self-hosted rather than loaded from a third party.

**Product and design records.** Wrote up the product truth behind the landing page for future design work, and the design record with its sidecar — palette, type, ring geometry, painting layers, the scroll motion — plus the surface brief that keeps the direction contract for anyone touching this page later.

**Testing it, and the bug that surfaced.** The ring stage's pure logic — which schemes sit on which ring, the scroll timeline, the ring's cap, the name-hiding rule — moved out of the component and into its own module, so it can be tested the same way the rest of the project's logic is tested, with the component left only to apply results to the page. New tests check that the rings carry exactly the published schemes, each on the ring for its own catalogue category, cross-checked against the backend's data so a new scheme fails the build until it appears on a ring; that the ring geometry in code matches the stylesheet; and that the scroll timeline and the name-hiding rule hold across ten different viewport shapes, from phones to very wide monitors. See Section 3 for what writing that last test found.

**Final report.** Updated it to cover the landing page, the new frontend tests, a browser layout check, and CI passing on the final revision — then, separately, removed two measurements the report had been stating that nothing in the system actually supports. See Section 4.

---

## 3. Problem faced and fix

**What broke:** the innermost ring's names were meant to fade out of view before the ring reached the edge of the frame, but on close-to-square viewports the ring reaches the frame edge earlier than on a typical phone or desktop screen. The names were written to fade over a *fixed* scroll distance, so on those viewports the ring hit the edge while its names were still mostly visible and got cut off mid-fade.

**Why:** the fade was tied to how far the page had scrolled, not to how far the ring itself had actually progressed toward its own cap — two things that only happen to match on the viewport shapes the fade was originally checked against.

**Fix:** the names now fade on the ring's own progress toward its cap instead of a fixed scroll range, so they are reliably gone before the ring reaches the edge on every shape tested. The regression test fails against the old, fixed-distance fade and passes against this one — this is the kind of bug that is very hard to catch by eye on a single development monitor and much easier to catch by testing ten viewport shapes deliberately.

---

## 4. A correction to the final report

Two measurements that the report had been stating — rule-set coverage across the catalogue, and a completion rate for live voice calls — were not actually backed by anything the system measures and records; they had drifted in as plausible-sounding numbers rather than numbers earned by an instrumented run. Dropped both rather than let them stand uncorrected. The report is smaller for it and more honest, which is the trade this whole project has tried to take every other time a similar question has come up.

---

## 5. Closing note

This is the last entry in this set. What remains is final-submission polish — the kind of thing that does not belong in a weekly log because it has no shape of its own, only a deadline.
