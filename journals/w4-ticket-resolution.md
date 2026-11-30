# Janmitra — Weekly Engineering Journal

## Week 4 — The Catalogue and Conversation Services

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Dhruv Srivastava (1024170394) |
| Status at end of week | Catalogue reads, search and publication written. Conversation state and the Time-to-Guidance clock written. Still nothing executed. |

---

## 1. Objective for the week

Two of the four service modules around the eligibility evaluator: the one that answers "what schemes exist and which one is this," and the one that answers "where is this call, and when did it actually get helped."

---

## 2. What was done

**Catalogue.** Reads join a service to the version it currently points at and require that version's status to be published — both conditions live in the SQL, so a draft cannot reach a citizen path even if a caller forgets to filter. Search is category-first, then deterministic token scoring over name, aliases and description: tokens are lowercased, stripped of a small stopword list that carries no signal in a spoken civic request, and scored in tiers so a verbatim name or alias match always outranks a long description. The same query returns the same order every run, with slug as the tie-break. Publication creates the service on first publication, computes the next version number from the highest existing one, writes a new immutable row, then repoints the current-version pointer — nothing existing is ever modified. The version diff flattens both payloads to dotted paths, so a reviewer sees the one field that changed rather than two walls of JSON.

**Conversation.** Create, get, get-active, append-event, mark-guidance-delivered, note-tool-failure, clear-tool-failures, set-category, end, and a time-to-guidance helper. `get_active` refuses a conversation that has already ended, so a stray tool call from a worker that has not noticed the call dropped cannot append to a finished transcript. `mark_guidance_delivered` is idempotent — it writes the guidance timestamp only when it is still empty, because the metric measures the *first* grounded answer and a metric that improves the more you talk is not a metric. `append_event` derives its sequence number inside the transaction and relies on a unique constraint to reject a concurrent duplicate. The tool-failure streak is maintained as a database column rather than in memory, because the streak is itself a handoff trigger and the next request may land on a different replica.

---

## 3. Decisions taken this week

| ID | Decision | Rationale | Alternatives rejected |
| --- | --- | --- | --- |
| D-34 | Discovery is deterministic keyword matching with category filtering first and slug as tie-break | Repeatability is required by both the load tests and the AI evaluation set | Vector search; unordered results |
| D-35 | Catalogue reads see only the currently published version, enforced in the query | A draft must never reach a citizen path, regardless of caller discipline | Filter in the service layer |
| D-38 | The guidance-delivered timestamp is written exactly once | A later answer must not improve the measured metric | Update on each grounded answer |

---

## 4. Carried into Week 5

The handoff service's trigger precedence table, and the audit writer both of the other services already quietly assume exists.
