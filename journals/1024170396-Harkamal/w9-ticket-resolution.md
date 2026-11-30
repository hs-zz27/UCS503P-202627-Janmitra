# Janmitra — Weekly Engineering Journal

## Week 9 — Running the Code for the First Time

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Harkamal Singh Lubana (1024170396) |
| Status at end of week | 197 tests collected, 194 passing, 3 `xfail` documenting one real defect the suite found. Lint clean. CI runs lint and tests on every push and the signal now means something. |

> **On this week's log.** This verification pass was done in one concentrated sitting rather than spread across several days, so this entry is not a day-by-day log. Recording it as spread-out would be a tidier journal entry and a false one.

---

## 1. Objective for the week

Make the statement from two weeks ago false: *the backend is structurally complete and has never been executed.* No new backend features until the existing ones have been run. Targets: test suites over every module written so far, at the level the requirement is stated at rather than the level of the function; CI running lint and tests on every push; an honest count at the end of what is covered and what is not.

---

## 2. What was done

Ten test modules, written module by module against the requirement each one exists to satisfy:

| Module | Tests | What it pins down |
| --- | --- | --- |
| `test_api_auth.py` | 13 | 401 for a missing/unknown key, 403 for a known key in the wrong role, across every router |
| `test_api_tools.py` | 28 | The four tools end to end over HTTP: citation and version on every factual response, the TTG stopping rule, the trace from conversation event to audit row |
| `test_api_dashboard.py` | 18 | Sessions, publication and version history, the reviewer's diff, the operator queue with its conversation context, audit filtering |
| `test_catalogue_service.py` | 17 | Search scoring and stable ordering, append-plus-repoint versioning, the field-level diff |
| `test_conversation_service.py` | 10 | The TTG clock written once and never back-filled, per-call event numbering, the failure streak |
| `test_eligibility_answers.py` | 42 | Answer coercion and validation, every comparison operator, document checklists, language fallback |
| `test_handoff_service.py` | 21 | The full trigger precedence table and the `new → contacted → resolved` walk |
| `test_model_adapters.py` | 24 | Mock determinism including reproducible failure injection, the failure adapter, the selection factory |
| `test_resilience.py` | 7 | Degrade-never-corrupt: an unavailable model still queues the handoff, never leaves a half-written call |
| `test_seed_records.py` | 6 | The loader refuses unverified records, by name, before touching the database |

186 tests added to the 11 already there. Two decisions deserve specific mention because they test design choices rather than functions: the TTG stopping rule — a cited match stops the clock, a second match does not move it, a `needs_more_info` result does not start it — is now impossible to make flattering by accident; and the handoff refusal — `request_handoff` returns a conflict and creates nothing when no deterministic trigger fired, asserted on the empty queue rather than only the status code.

I did not write the seed fixtures this week. The `applies_when` blocker that stopped me earlier is gone — the guard extension arrived in the merge and my tests cover it — so the only thing standing between here and the fixtures is the review work itself. I also did not touch the frontend or the voice worker beyond reading them.

---

## 3. Problem faced and fix

**What broke:** three sites in the tool endpoints increment the conversation's tool-failure streak and then raise an HTTP error — the not-found for an unknown slug, and the validation error for a bad answer. The database layer rolls the session back on any exception leaving the request, so the increment never survives the request that made it. The counter stays permanently zero and the tool-failure handoff trigger is unreachable through the API — a citizen whose answers the agent repeatedly cannot parse is never escalated to a person on that basis, which is exactly the failure mode the trigger exists to catch.

**Why:** found not by reading the code but by asserting the *requirement* over HTTP — call the tool twice with a bad slug, then request a handoff with signals that should fire nothing else, and expect the tool-failure trigger. It returned a conflict instead. Confirmed by temporarily committing after each failure note and re-running: all three tests flipped to passing, then reverted.

**Fix:** not applied this week, deliberately. The obvious fix commits mid-request inside a dependency whose whole contract is one session per request, committed on a clean exit — safe today only because nothing else is pending in these three paths, not a guarantee for whoever adds a write above the failure point later. That is a transaction-boundary decision in a shared dependency and belongs in its own reviewed change, not a footnote in a test commit. The three tests are marked `xfail(strict=True)` so the build fails loudly the moment someone fixes it, rather than the suite quietly staying green on a bug.

Three smaller things also worth recording from this same sitting: three of my own test expectations turned out to be wrong, not the code — a search-scoring assumption, a version-isolation assumption, and an assumption about which question the engine should ask next when a guard is itself unanswered — in all three cases I changed the test, not the code, because the opposite temptation (adjusting the code until the test I first imagined passes) is how a suite quietly stops being evidence. And writing synthetic rule sets, a two-character question id failed validation — the schema's minimum-length constraint on identifiers reaching into a place I did not expect, which is what a frozen canonical record is supposed to do.

---

## 4. Carried into Week 10

A written, honest account of what this week's SQLite-backed suite does *not* cover — the JSONB column path, concurrent writes, and migration drift — feeding into the project's first external report.
