# Janmitra — Weekly Engineering Journal

## Week 6 — The Tool Surface: Typed Envelopes and the Four Endpoints

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Harkamal Singh Lubana (1024170396) |
| Status at end of week | Four typed tool endpoints exist over HTTP: `find_service`, `check_eligibility`, `get_documents`, `request_handoff`. A citation-schema gap found while preparing fixtures is closed. Still nothing executed. |

---

## 1. Objective for the week

Put a surface on the evaluator, in the order the build plan insists on: **tools before voice**. Every capability the voice agent will eventually call is first a plain HTTP endpoint with a typed request and a typed response, so that when the telephony leg is integrated later and something goes wrong, a voice problem can be told from a logic problem in one `curl`.

---

## 2. What was done

### Typed tool envelopes

A shared `ToolRequest` base carrying `conversation_id` and `language`, so every tool call is attached to a call and knows which language to answer in. `ServiceSummary` is what discovery returns — name, category, description, benefit and eligibility summaries, whether the scheme is rule-backed, the version number, the citation, and the match score — deliberately not the full record, since shipping an entire rule set into a voice context is wasted tokens and latency. `CheckEligibilityResponse` carries the outcome, the per-condition trace, missing answers, failed conditions, next questions, document checklist, version, citation, and a spoken disclaimer that is part of the response rather than left to a prompt. Requests forbid unknown fields, so a misspelled field fails loudly.

### The four tool endpoints

Each handler follows the same shape: load and check the conversation, do the deterministic work, write a conversation event and an audit event, return the typed response. The TTG clock stops on a cited scheme match, a decided eligibility result, or a delivered document checklist — never on a follow-up question, because `needs_more_info` is not guidance and letting it stop the clock would make the primary metric meaningless.

**`find_service`** records the category on the conversation, searches, and on zero matches returns a *suggested* handoff trigger rather than creating one — the decision still runs through `request_handoff`. **`check_eligibility`** refuses with a conflict, not an error, when a scheme has no rule set, and an answer-validation failure returns 422 and increments the tool-failure streak — repeated bad extractions are meant to eventually trip the tool-failure handoff trigger. **`get_documents`** exists separately so a citizen who only wants the paperwork is not forced through an eligibility interview. **`request_handoff`** computes the trigger from reported signals and the conversation's own failure streak, refuses with a conflict if nothing fires, drafts a summary from the transcript if none was given (falling back to the trimmed transcript if that call fails), and returns a spoken confirmation phrased as a helpline transfer with no case ID read out.

---

## 3. Decisions taken this week

| ID | Decision | Rationale | Alternatives rejected |
| --- | --- | --- | --- |
| D-42 | Every factual tool response carries both the citation and the service version number | A citation without a version cannot be verified once the record moves on | Citation only |
| D-43 | Tool request models forbid unknown fields | A misspelled field must fail loudly, not silently take a default | Ignore extras |
| D-44 | The TTG clock stops on a scheme match, a decided eligibility result, or a delivered checklist — never on a follow-up question | A metric that a clarifying question can improve is not measuring guidance | Stop on any tool response |
| D-45 | `request_handoff` refuses when no deterministic trigger fires | Makes handoff precision a property of the system, not of the prompt | Create a handoff whenever asked |

---

## 4. Problem faced and fix

**What broke:** every service record's citation carries a `verified_on` date, and the project's own working document describes the catalogue as verified and human-reviewed. Preparing the first seed fixtures surfaced the problem — a seeded record would carry a verification date that no human had earned, indistinguishable from one someone had actually checked against the official page.

**Why:** the citation schema had no way to distinguish "a date exists" from "a human actually checked this."

**Fix:** `Citation` now carries a `verification_state`, either `pending_review` or `verified`, defaulting to `pending_review`, plus `verified_by`, which the schema requires once the state is `verified`. Seeded and freshly imported records are `pending_review`; a record becomes verified only when a named team member checks it against the official source. No scheme is allowed to appear in a demo or pilot run while still `pending_review`. This was worth catching now — by the time a dozen fixtures existed with unearned dates there would have been no way to tell which had actually been checked.

---

## 5. Carried into Week 7

The dashboard routers the admin and operator screens will use, and an honest look at how much of this has actually been run.
