# Janmitra — Weekly Engineering Journal

## Week 4 — The Eligibility Evaluator: Three-Valued Logic

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Harkamal Singh Lubana (1024170396) |
| Status at end of week | The eligibility evaluator core is written as pure functions over a rule set and a dictionary of answers. No database, no network, no model, and — held deliberately — no voice. Still not executed. |

---

## 1. Objective for the week

Everything Janmitra tells a citizen with a correctness obligation attached — you qualify, you do not, bring these documents — is supposed to be decided by code we can test, not by a language model. This week was the first and most important piece of that code: the evaluator itself.

We also held to the build-plan rule **tools before voice**: nothing written this week knows that a phone call exists, so a voice-leg problem later cannot be confused with a logic bug here.

---

## 2. What was done

Before writing the evaluator we wrote down what the answers *should* be for the flagship scheme — the age boundary at exactly 18, an applicant who has answered nothing, an applicant who has answered everything but one question, an applicant who fails one mandatory condition while another is still unanswered. That last case decided the design: if a citizen has already failed a mandatory condition, no further question can rescue them, so the evaluator must return a decisive result rather than continue asking. Conversely, a simply-unanswered condition must produce *I need to ask you something else*, not *no*.

So the evaluator is **three-valued**: true, false, and unknown, where unknown means nobody has asked yet. Treating a missing answer as false would be the single most damaging bug this system could ship.

Written as pure functions, with four entry points: `validate_answers`, `evaluate`, `next_questions`, `build_document_checklist` (this last one takes the whole record, since documents live outside the rule set). Answers are validated and coerced against the question types first; a validation failure raises rather than degrading into a verdict, because a bad extraction from the model must surface as a validation error and never as a wrong eligibility result. The evaluator returns a full trace — every condition, whether it passed, failed or is unknown, which answer it depended on, and the source sentence behind it — so the agent can say *why*, and so boundary tests can assert condition by condition rather than only the final verdict.

Combination follows the decision groups: `all_of` — any false condition is a failure, any unknown is undecided; `none_of` — any true condition is a failure, any unknown is undecided; `any_of` — decisive only when every branch is known.

---

## 3. Decisions taken this week

| ID | Decision | Rationale | Alternatives rejected |
| --- | --- | --- | --- |
| D-29 | Eligibility evaluation is three-valued: a missing answer is *unknown*, never false | Telling a citizen they do not qualify because nobody asked is the worst failure this system could have | Two-valued logic treating missing as false |
| D-30 | A definite failure is decisive even while other conditions remain unknown | No further question can rescue a mandatory condition that has already failed | Ask every question before deciding anything |
| D-31 | Answers are validated and coerced before evaluation; a validation failure raises | A bad extraction must surface as a validation error, never as a wrong verdict | Coerce leniently and evaluate anyway |
| D-32 | The evaluator returns a per-condition trace, not just a verdict | The agent must be able to say *why*; boundary tests assert per condition | Return the outcome only |

---

## 4. Carried into Week 5

Answer validation per type, the document checklist, language fallback, and — found while encoding the flagship scheme's real published rules — a gap in how much the flat condition model can express.
