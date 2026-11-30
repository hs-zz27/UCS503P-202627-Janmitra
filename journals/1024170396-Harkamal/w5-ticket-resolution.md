# Janmitra — Weekly Engineering Journal

## Week 5 — Answer Validation, the Document Checklist, and a Rule the Model Could Not Express

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Harkamal Singh Lubana (1024170396) |
| Status at end of week | Answer coercion, document checklist and language fallback finished. Encoding the flagship scheme's real rules exposed a genuine gap in the condition model; a fix is chosen and specified, implementation deferred. |

---

## 1. Objective for the week

Finish the evaluator's supporting pieces, then try to actually encode the flagship scheme's published eligibility rules against it — the first real contact between our data model and an official government rule.

---

## 2. What was done

### Answer validation

Each answer type has its own coercion, strict where being lenient would be dangerous: boolean accepts real booleans and yes/no/true/false strings and nothing else; integer and number reject booleans outright, because Python would otherwise happily treat `True` as `1` and silently satisfy an age condition; enum requires membership in the declared options; declared min/max are enforced during coercion, so an implausible transcribed age of 900 fails validation instead of producing a confident verdict. `gt`, `gte`, `lt`, `lte` and `between` raise on a non-number, including a boolean — an ordering comparison against a string would otherwise compare lexicographically and produce a confident wrong answer. Unknown keys are ignored rather than rejected, because a voice transcript carries detail the rule set does not use. Failures are collected and raised together as one error.

### Document checklist and language fallback

Deterministic selection, sharing the same comparison evaluator as the rule engine so the two can never disagree about what an answer means. A document whose gate is false is dropped; one whose gate is unknown stays in the list marked `conditional`, naming the question it depends on — on a phone call, "you may also need your caste certificate, depending on your category" is more useful than silence. Language handling picks a localised string off the record and falls back to English; that fallback is a correctness decision, not laziness — the record holds the verified text and the model translates it at speaking time, so a missing translation must degrade to explained English, never to a missing fact.

### Where the rule model broke

Encoding the flagship loan scheme, we hit this published requirement: an applicant needs a minimum educational qualification **only** for projects above ₹10 lakh in the manufacturing sector, or above ₹5 lakh in the service sector. The requirement is conditional on two other answers at once, and the threshold itself depends on one of them — our flat `all_of`/`any_of`/`none_of` list cannot say that. See Section 4.

---

## 3. Decisions taken this week

| ID | Decision | Rationale | Alternatives rejected |
| --- | --- | --- | --- |
| D-33 | A document gated on an unanswered question stays in the checklist, marked conditional | On a phone call, "you may also need X" is more useful than silence | Drop unresolved documents |
| D-41 | Conditions gain an optional `applies_when` guard list (design agreed, implementation deferred) | Real official rules are conditional on other answers; the flat model cannot express them | Derived question computed by the model; nested boolean expression tree |

---

## 4. Problem faced and fix

**What broke:** the flat list of conditions, combined only by `all_of`/`any_of`/`none_of`, cannot express a rule that only *applies* above a sector-dependent cost threshold.

**Why:** our Week 1 data model assumed every condition in a rule set always applies; it had no way to say a condition is sometimes irrelevant depending on other answers.

**Fix (chosen, not yet implemented):** give each condition an optional `applies_when` list of guard comparisons, all of which must hold for the condition to apply. We rejected asking the agent for a derived answer (moves a piece of the eligibility rule into the model, breaking the project's central invariant) and rejected a nested boolean expression tree (fully general, but much harder for a human reviewer to read). The guard reads the way the official text reads — "for projects above X in sector Y, the applicant must…" — and keeps a rule set a flat, reviewable list. Semantics: if a guard is false the condition is neutral (skipped in `all_of`, ignored in `any_of`, skipped in `none_of`); if a guard is unknown, the condition is unknown and the *guard's* question is what gets asked next, not the condition's. We separately caught a trap while specifying this: making an inapplicable condition evaluate to *true* works for `all_of` and breaks `none_of` — neutral has to mean ignored by whichever group references it, not a fixed boolean.

The evaluator still implements only the flat model; the guard extension is deferred and the flagship scheme is not yet claimed as fully encoded.

---

## 5. Carried into Week 6

The typed tool surface over this evaluator — four HTTP endpoints the voice agent will eventually call.
