# Janmitra — Weekly Engineering Journal

## Week 7 — The Failure and Gemini Adapters, and Access Control

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Dhruv Srivastava (1024170394) |
| Status at end of week | All three model adapter modes exist behind one interface, selected by configuration. Role-based access control enforced by a real dependency. Nothing executed. |

---

## 1. Objective for the week

Finish the adapter family, and make sure the three seeded accounts actually mean something rather than just being documented.

---

## 2. What was done

The failure adapter raises an unavailable-model error from every method, existing purely so the requirement that a failed model call must return a recoverable message and must not corrupt a handoff or service record has something that can actually be run against. The Gemini adapter imports the provider SDK lazily inside its constructor, so the package's absence is a clear configuration error at startup rather than an import error at collection time; it uses JSON response mode at zero temperature, parses, then validates through the same Pydantic gate as the mock. Its system instructions state explicitly: never invent scheme facts, copy values from the source, omit any field the source does not support. A factory selects the active adapter by configuration and caches one instance per process, refusing real mode outright when no API key is configured rather than failing on the first citizen call.

Access control: three seeded keys, one header, a role enum, and a dependency factory returning 401 for an unknown key and 403 for a known key in the wrong role. Tool routes accept voice and admin; the operator queue accepts operator and admin; version history, publication and audit are admin only. It is intentionally not an auth product, and intentionally not a comment either — the unauthorised-action tests need something that actually refuses.

---

## 3. Decisions taken this week

| ID | Decision | Rationale | Alternatives rejected |
| --- | --- | --- | --- |
| D-48 | The Gemini SDK is an optional dependency, imported lazily | Backend, tests and a future load rig must all run without it | Hard dependency |
| D-49 | A failed summary call degrades to the raw transcript rather than failing the handoff | Never drop a citizen because a model call failed; the operator gets worse prose but the same context | Fail the request; queue with an empty summary |
| D-51 | Role checks are a real dependency returning 401 and 403 | The unauthorised-action tests need something that actually refuses | Document the roles; enforce later |

---

## 4. Carried into Week 8

The domain-error registry and the application factory that wires everything written so far into one app.
