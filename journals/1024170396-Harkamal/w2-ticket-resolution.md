# Janmitra — Weekly Engineering Journal

## Week 2 — Scope Reconciliation and Freezing the Canonical Service Record

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Harkamal Singh Lubana (1024170396) |
| Status at end of week | Governing scope resolved in favour of the submitted proposal. The canonical service record frozen as a validated schema. No persistence model, no endpoint, nothing executed yet, by design. |

> **On individual logs.** From this week, shared sections (objective, decisions, risks) remain common to the team where the week's work genuinely was joint; each member's journal additionally carries an individual work log.

---

## 1. Objective for the week

Two things had to be settled before a single line of feature code was worth writing.

**First, which document governs.** We were carrying two incompatible scope documents: the submitted proposal, and an earlier internal note that had quietly narrowed the build. Building against both was not possible.

**Second, the canonical record shape.** Our design has five surfaces reading the same scheme record — discovery, document checklist, eligibility, citations and the admin screen. If that record's shape is still moving when those surfaces are written, every change costs five edits. So this week's engineering objective was deliberately narrow: freeze the schema and write nothing that consumes it yet.

---

## 2. What was done

### Scope reconciliation (joint)

We put the submitted PDF and the internal lean note side by side and worked through the seven dimensions where they disagreed. The decision was that **the submitted proposal governs, without exception** — it is the document the mentor was given and the one the project will be graded against. The two consequences that matter most: telephony/SIP into LiveKit stays the citizen channel (the browser harness is a test harness, never described otherwise), and ten-plus Indian languages stay in scope, with anything unmeasured described as *supported but untested*, never validated. The proposal was revised accordingly this week. We also wrote `context.md`, the working handoff document any teammate or mentor can read cold.

### The canonical service record (individual)

I wrote the schema as a set of Pydantic v2 models with `extra="forbid"` throughout, so a typo in a hand-written fixture is a parse error rather than a silently ignored field:

- `ServiceRecord` — slug, name, aliases, category, description, benefit and eligibility summaries, optional rule set, documents, steps, citation.
- `LocalizedText` — any short string the agent may read aloud; English is the mandatory pivot, other languages optional.
- `RuleSet` — `questions`, `conditions` and a `decision`, all data, not code.
- `EligibilityQuestion` — id, prompt, answer type (boolean, integer, number, enum, string), plus options, unit, min and max.
- `Comparison` — one leaf test: a question id, an operator (`eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `in`, `not_in`, `between`) and a constant from the official source.
- `Condition` — a *named* comparison carrying a description and the sentence from the official source that justifies it.
- `Decision` — `all_of` / `any_of` / `none_of` over condition ids.
- `RequiredDocument` and `Citation`.

Naming the conditions rather than nesting one big boolean expression was deliberate: a named condition can carry its own justification text and be reported individually, which is what lets the agent say *why* a citizen did not qualify.

The rule set is data inside the record, not code and not a side table — a scheme becomes rule-backed by adding JSON questions and conditions, which is the shortcut the whole eligibility plan rests on.

---

## 3. Decisions taken this week

| ID | Decision | Rationale | Alternatives rejected |
| --- | --- | --- | --- |
| D-19 | The submitted proposal PDF is the sole source of truth for scope | It is the document submitted and graded | Build to the private note; maintain both |
| D-20 | Telephony/SIP into LiveKit remains the citizen channel; browser/recorded audio is a test harness only | Removing the smartphone/data-connection barrier is the point of the project | Web-only voice with phone as future work |
| D-22 | Freeze the canonical service record before writing any endpoint | Five surfaces read it; a moving schema costs five edits per change | Evolve the schema alongside the features |
| D-23 | Eligibility rules are JSON data inside the versioned record, with no `eligibility_rule` table | A rule change must go through the same review gate as any other change | Separate rules table, as in the Week 1 sketch |
| D-25 | `LocalizedText` requires English as a pivot and falls back to it | A missing translation must never become a missing fact | Per-language records; fail on missing translation |

---

## 4. Carried into Week 3

The schema's own internal-reference validation and the persistence model it will be stored in — the two things that have to exist before anything can read or write a record.
