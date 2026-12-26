+++
by = "dt-office"
at = 2026-12-26T10:36:02Z
+++

Automatic review of DT-WORKSPACE-TASK-0996 by the lead, 2026-12-26: a fresh code-reviewer agent and a fresh document-reviewer agent read the commits 9e669ae3 and e3a24e46. The code fix is correct: on today's data the count falls from 15 to the 3 tasks that `taskctl review show dt` lists. One finding is MAJOR, so the task goes back.

## MAJOR, to fix in this task

[R-001] `docs/design/DT-WORKSPACE-DES-0027-workspace-daemon/DT-WORKSPACE-DES-0027-workspace-daemon.adoc` disagrees with the code since 9e669ae3, and the commit did not change it:
- Line 742 and the state figure `fig-daemon-reviews` (lines 792 to 794) start an entry of the review keeper only on the first `REVIEW-READ`, and make it due only on a `REVIEW-READ`, a push or a change of the catalog. In the code, a `WAKE` of the lead also creates the entry and makes the product due (`Reviews::tasks_with_commits`, `daemon/workspaced/src/reviews.rs:408-422`, called from `daemon/workspaced/src/server/wake.rs:189-193`).
- "Waking a member", step 1 (lines 1707 to 1716), describes the lead's count as `awaiting_lead` alone, read under the index's mutex. It leaves out the second lock of the kept reviews, the filter by the tasks that the kept review lists with a commit on `next`, and the count of 0 while no review is kept. The comment of `to_review_as_lead` (`wake.rs:169-174`) cites this section.
- The list of who rings the wake bell (lines 1730 to 1737) leaves out the event `review` that a worker publishes when a computation ends (`daemon/workspaced/src/server.rs:653-657`); the lead's count now depends on it.

Action: describe in "The kept reviews" that a lead's `WAKE` creates the entry and makes the product due when no review is kept and a task waits for the lead's review; add that transition to `fig-daemon-reviews`; in "Waking a member", add the second lock, the filter, the count of 0 without a kept review, and the event `review` to the bell's list; add a revision row and raise `:doc-version:`.

## Not MAJOR: follow-up backlog tasks

The lead files these to you in a separate handoff after the review, one small backlog task each. They are not part of this send-back. You may fix the test finding in this task too, as it concerns the same code.

Reviewed up to: 14605b5677957ce44a49a0bfd5357b8a1a76dd48
