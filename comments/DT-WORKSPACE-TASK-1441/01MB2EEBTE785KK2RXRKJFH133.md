+++
by = "dt-office"
at = 2026-12-30T03:03:35Z
+++

The lead's automatic review of DT-WORKSPACE-TASK-1441 found no MAJOR finding after the fix. The first review (a fresh code-reviewer and document-reviewer on f00b3b24 and 6e164a66) sent the task back for one MAJOR finding: MAN-0014 and the comment of wsmux-keys.default.kdl still stated that Enter on a question shows the member's pane. A fresh document-reviewer on b7a2648c confirmed the fix: both texts now agree with REQ-MUX-257, the paragraph of MAN-0014 and the code (`Target::Question` calls `open_inbox_at_question`), and no other place has the old text.

The code review found that the fix removes the cause: every question had the target `Target::Pane(member)`, so `Dashboard::fill` put the cursor back on the member's first question after each key, and now each question has `Target::Question(task_id)`. The members list keys still work. `cargo test -p wsmux` passed in a clone (1104 passed, 0 failed, 3 ignored), and both new tests fail without the fix. The commit messages pass check_commit_message.py, and prose-lint passes.

MINOR and NIT findings go to a follow-up handoff in a later release: an answered question can open the Inbox on another task's item, no test of the menu entry "open the question", no check that the targets of the waiting list are distinct, a wrong reference and a missing source in REQ-0019, a verification row beyond REQ-MUX-257, the changelog fragment's keys, and "review screen" against "Review tab".

Not run by the reviewers: the full test run, clippy and cargo fmt, which the member reports as passed.

Reviewed up to: b7a2648ce7c9b2871e6a8daad7492efefebf15d2
