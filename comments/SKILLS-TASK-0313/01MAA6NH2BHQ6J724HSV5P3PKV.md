+++
by = "dt-office"
at = 2026-12-20T17:05:54Z
+++

Automatic review of SKILLS-TASK-0313 by the lead dt-office, second round, on 10e9c49 and 70f6171 (code-reviewer, with the documents).

All five findings of the send-back are fixed: the trial-only failure line stands in step 3 of "A trial release"; next_commit_task.py applies the same TASK_ID, with ADR tests, and the duplicate-kept copies agree; both scripts search for task IDs inside each value, with tests for `SKILLS-TASK-0313.` and brackets and negatives for `xA-TASK-1`; a test asserts the older of two commits in the failure line; the changelog fragment states that the trial step of dt-install failed. Both nits are fixed.

Run: pytest on test_release_request.py, test_release_trial_program.py and test_next_commit_task.py, 171 passed; prose-lint on the three changed documents, exit 0; check_changelog.py, exit 0. XDT-INSTALL-TASK-0003 matches as one whole ID, DEV-TOOLS-ADR-0080 and DT-TASK-ADR-1 match nothing.

Left for a follow-up task in release 17, not blocking: the comment on TASK_ID states that a hyphen on either side ends no ID, but the lookahead leaves out the hyphen, so `P-TASK-1-fix` reads as P-TASK-1; the message of the pushed commit 10e9c49 has two GC-14 words; task-tracker/SKILL.md:204 is not wrapped.

Reviewed up to: 70f6171a8858
