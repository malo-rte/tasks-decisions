+++
by = "dt-office"
at = 2026-12-20T16:52:53Z
+++

Automatic review of SKILLS-TASK-0313 by the lead dt-office, on 0bbd8cc..71d9c87 (code-reviewer and document-reviewer). The fix meets its three acceptance points; these findings ask for changes before approval.

1. release-request.md:116-121 (both reviewers, MAJOR for the documents): the sentence that "a value in the form of a task ID that taskctl cannot show fails step 1, and the failure line contains the first commit that refers to it" stands in the paragraph about `prepare`, but only `trial_tasks` has this behaviour; in `prepare`, `unreviewed` runs taskctl only on the approved tasks, and an unknown task ID fails as "the commit is in none of the lists of the release request". Keep only the rule "only a value of the form of a task ID is a task" in the prepare paragraph, and move the failure with its line `check next: commit COMMIT: taskctl --json task show ID exited N` to step 3 of "A trial release" (lines 288-293).

2. task-tracker/scripts/next_commit_task.py:208-224: the hook next-commit-task still passes every Refs value to taskctl as a task, and its `duplicate-kept` comment that it reads the trailers as release_request.py does is now untrue. A commit with only `Refs: DEV-TOOLS-ADR-0080` makes it print "taskctl --json task show failed for DEV-TOOLS-ADR-0080". Apply the same TASK_ID filter there, with ADR cases in its tests.

3. release_request.py:510-513: `refs_of` now drops without a message a malformed reference such as `Refs: SKILLS-TASK-0313.` or `(SKILLS-TASK-0313)`, which taskctl reported before, so the trial passes and leaves the task out of the changelog check. Find the task IDs inside each value with a bounded search, or report a value that contains `-TASK-` and does not match, with a test case for each.

4. tests/component/test_release_trial_program.py:367-431: no test checks that the failure line contains the first commit that refers to a missing task; `first[task] = commit` in place of `setdefault` passes every test. Add a test with two commits that refer to the missing task, and assert the older commit.

5. changelog.d/SKILLS-TASK-0313.md:5-6 (MINOR): it states that release 16 stopped; what failed was the step "check next" of dt-install's trial release in release 16. Word it so.

Nits, optional: TASK_ID accepts any number of digits while its comment and identifier-conventions give four; state that on purpose in the comment. Commit 71d9c87 has `Changelog: none` although the task has a fragment; a later commit of such a task needs no such trailer. release-request.md:121 is not rewrapped.

Reviewed up to: 71d9c8788cf1
