# Janmitra — Weekly Engineering Journal

## Week 13 — A Merge Conflict Across Nearly Every Test File, and Closing Out

| Field | Value |
| --- | --- |
| Course | UCS503 / UCS503P — Software Engineering |
| Institute | Thapar Institute of Engineering and Technology, Patiala |
| Project | Janmitra — a voice-first civic scheme guidance platform |
| Member | Dhruv Srivastava (1024170394) |
| Status at end of week | My branch is merged cleanly with the main line. All test modules reconcile to one consistent suite. Nothing of mine left to do beyond review once the final report and the frontend work from the rest of the team land. |

---

## 1. Objective for the week

Get the previous week's fix and the retrieval improvements onto the main line without losing anything that had landed there independently in the meantime, then spend the rest of the term available for review rather than new feature work of my own.

---

## 2. Problem faced and fix

**What broke:** merging my branch back into the main line produced conflicts across almost every test file in the backend — the test harness, the authentication tests, the tool-endpoint tests, the dashboard tests, the catalogue, conversation, eligibility, handoff, model-adapter, resilience and seed-record tests, along with journal files from the rest of the team.

**Why:** while I had been working on the voice agent's retrieval and the tool-failure fix, Harkamal had independently run his full verification pass on the main line — writing ten new test modules and nearly two hundred tests over the same backend code my own branch had been quietly diverging from. Two people extending the same test surface in parallel, on different branches, for more than a week, is exactly the situation that produces this kind of conflict; it is not a sign that either side did anything wrong.

**Fix:** went through each conflicted file and reconciled the two sets of changes by hand rather than mechanically picking one side — keeping Harkamal's new test modules in full, and re-applying my own retrieval tests and the now-passing tool-failure tests on top of them rather than letting either version silently overwrite the other. Re-ran the full suite afterward to confirm the reconciled files collect and pass together, not just that the merge completed without the tool flagging a conflict marker.

---

## 3. Closing note

With the voice pipeline, the deployment foundations, the migration, the guard extension, CI and this merge all landed, my own queue of backend-and-voice work is empty going into the final stretch. What is left for me is review: watching the frontend redesigns and the final report land from the rest of the team, and confirming nothing in either changes a contract the backend depends on.
