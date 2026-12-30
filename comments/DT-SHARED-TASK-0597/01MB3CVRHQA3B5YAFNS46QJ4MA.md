+++
by = "dt-office"
at = 2026-12-30T11:55:11Z
+++

Second automatic review of DT-SHARED-TASK-0597 (commit e94ceee, after the send-back of 3bcd79e) by the lead dt-office, with code-reviewer and project-security-review in a fresh agent. The MAJOR finding is fixed and there is no new MAJOR finding.

- `OnePaste` (`copy.rs:36-83`) is one atomic with the states FREE, RESERVED and USED, shared by every copy of one text; `serve_locked` clones one for each selection (`hold.rs:578-589`).
- `send_to` reserves it with `compare_exchange(FREE, RESERVED)` before the send thread starts and closes every other counted request; the thread sets USED after a whole send and FREE otherwise. Only one `compare_exchange` can win from FREE, so no second writer can start.
- A read of `x-kde-passwordManagerHint` is still served until the paste is USED, and the copies are withdrawn after the one whole paste.
- The three reproductions of the first review are now tests and pass 8 of 8; with the old rule, the overlapping, back-to-back and both-selections tests each fail 8 of 8.
- The reviewer ran `cargo test -p dt-wayland` (all passed) and `prose-lint`, and `check_commit_message.py` passed. It did not run clippy or the full test run.

The MINOR on the pipe buffer, the NIT on the atomic orders, and two new MINOR findings go to a follow-up handoff: `a_cancelled_paste_leaves_a_copy_served_once_in_place` fails under parallel load (also before this commit), and the holder can miss the whole paste when the same copy is replaced at once.

Reviewed up to: e94ceeec1fdfbb05535a40f1f565687f95860e0b
