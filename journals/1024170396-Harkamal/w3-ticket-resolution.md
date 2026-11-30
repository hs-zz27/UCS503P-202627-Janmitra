# Janmitra — Weekly Engineering Journal

## Week 3 — Schema Self-Validation and the Persistence Model

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Harkamal Singh Lubana (1024170396) |
| Status at end of week | The canonical record validates itself at parse time. All seven persistence tables written, with non-destructive versioning. Still no endpoint, nothing executed. |

---

## 1. Objective for the week

Last week froze the record's shape. This week made two things true about it: that a bad fixture fails to load instead of loading wrong, and that there is somewhere durable for a published record to live without ever being mutated in place.

---

## 2. What was done

### Validation the schema does on itself

Four checks that run at parse time: a condition may only test a question the rule set actually declares; a decision may only reference conditions that exist; condition ids must be unique within a rule set; a document may only be conditional on a question the rule set asks. An enum question with no options, and a non-enum question that declares options, are both rejected too. `between` requires a two-element value and `in`/`not_in` require a list.

These are cheap to write and they catch the specific class of mistake a tired human reviewer makes while encoding a scheme at speed. I would rather a fixture fail to load than have it load and quietly never fire a condition.

### Persistence model

Wrote all seven tables from the Week 1 data model: `services`, `service_versions`, `source_snapshots`, `conversations`, `conversation_events`, `handoff_requests`, `audit_events`.

- **Publication is append-plus-repoint.** `service_versions` rows are immutable. Publishing writes a new row and moves `services.current_version_id`; nothing is ever updated in place and nothing is deleted. Version numbers are unique per service by constraint, not by convention.
- **The circular foreign key.** `services.current_version_id` points at `service_versions`, which points back at `services`. Resolved with `use_alter=True` on the service-side constraint and a `post_update` relationship, so the constraint is emitted after both tables exist.
- **`conversation_events` has a unique constraint on `(conversation_id, seq)`.** The sequence number is derived inside the transaction, so two API replicas writing a turn to the same call concurrently cannot both succeed at the same position.
- **`conversations.tool_failure_streak`** is a column, not an in-memory counter, because "tools failed repeatedly" is a handoff trigger and has to survive the request landing on a different replica.
- **`audit_events` carries `request_id`** alongside actor, action, entity type and entity id.
- JSON columns are declared with a portable type and a JSONB variant for Postgres, so unit tests will later run without a database container while staging and production still get indexing.

The one deliberate departure from the Week 1 ER sketch: **`eligibility_rule` is not a table.** The rule set lives inside the versioned record payload, so changing a rule is necessarily a new version passing through the same human review gate as any other change.

I wrote no Alembic migration this week — the schema is settled but not yet materialised into a versioned migration. That is a gap I am deliberately leaving open rather than generating one against a model I might still adjust while writing the evaluator against it next.

---

## 3. Decisions taken this week

| ID | Decision | Rationale | Alternatives rejected |
| --- | --- | --- | --- |
| D-24 | The record validates its own internal references at parse time | Catches unresolvable conditions and orphaned documents before they become a wrong answer to a citizen | Validate at evaluation time; trust the reviewer |
| D-26 | JSON columns declared portable with a JSONB variant for Postgres | Unit tests can later run in seconds without a container while production keeps JSONB indexing | Postgres-only columns and a test container for every run |
| D-36 | Publication is append-plus-repoint; version rows are immutable | Non-destructive versioning is a graded deliverable and an audit requirement | Update in place with a history table |

---

## 4. Problem faced and fix

**What broke:** `services.current_version_id` and `service_versions.service_id` reference each other, so neither table could be created first under a naive foreign-key declaration.

**Why:** a genuinely circular dependency between the two tables — the one place in the schema where "which table goes first" has no answer.

**Fix:** declared the service-side foreign key with `use_alter=True` and made the relationship `post_update`, so SQLAlchemy emits that constraint only after both tables already exist.

---

## 5. Carried into Week 4

The eligibility evaluator — the module the project's correctness claim rests on — now that the record it reads has a frozen, validated shape and somewhere to live.
