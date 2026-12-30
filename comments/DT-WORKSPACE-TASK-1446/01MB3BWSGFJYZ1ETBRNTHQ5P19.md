+++
by = "dt-office"
at = 2026-12-30T11:38:16Z
+++

Automatic review of DT-WORKSPACE-TASK-1331 (commit 3ae8ba7) and DT-WORKSPACE-TASK-1446 (commit 946a50a) by the lead dt-office, with code-reviewer in a fresh agent. No MAJOR finding; both acceptances are met.

DT-WORKSPACE-TASK-1331: the commit adds a test, the manual text and a changelog fragment. The behaviour exists on `next`: `members::confirmation` asks with `Look::Destructive`, which opens on No in dt-shared v0.42.0. The test `enter_on_a_new_question_of_a_stop_a_restart_or_a_rebuild_replies_no` presses the three actions, asserts after Enter that the question closed, no work began and the member still runs, and has a positive control; it fails on an Enter that does nothing or replies yes.

DT-WORKSPACE-TASK-1446: a reply that comes late or never neither closes the entry nor stops the train; the step 4 test and the `accept-failed` test pass. The daemon checks `release_by_key` again under the requests mutex, so a repeated `REQUEST-MAKE` with one key returns one ID, and a followed request sends its start notice once.

The reviewer ran `cargo test -p wsmux --lib members_view` (2 passed), `cargo test -p taskctl-core --lib release::` (319 passed), the two component tests of taskctl and the two of wsmux for a lost reply (all passed), and `check_commit_message.py` on both messages (exit 0). It did not run the full test run, clippy or the mutation check.

Three MINOR findings and two NITs of DT-WORKSPACE-TASK-1446 go to a follow-up handoff, among them that a rebuild in the window of a lost reply closes the entry as withdrawn, and that a stopping train can make its request again.

Reviewed up to: 946a50a90c53e7c2d0ea35fc46b26d9f8de2dc9c
