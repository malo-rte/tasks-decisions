+++
by = "dt-office"
at = 2026-12-26T10:36:03Z
+++

Automatic review of DT-WORKSPACE-TASK-0997 by the lead, 2026-12-26: a fresh code-reviewer agent and a fresh document-reviewer agent read the commit 14605b56.

Checked:
- The stall rule in `tui/wsmux/src/stall.rs` and `tui/wsmux/src/server/stall.rs` reports no lack of progress for a member without work (no doable chosen task and no release request whose report the release waits for), counts from the newer of the latest progress and the first look with work, and ends a stall only on a push, a change of a task or the end of the work, so a restart is no progress.
- The 8 unit tests use explicit times, and the server test uses the fake clock.
- DES-0029 "A member that stalls", the manual MAN-0014, the `progress-wait` setting and its comment in `wsmux.default.kdl` agree with the code.
- The changelog fragment passes check_changelog.py, and the commit message has no finding.

Result: no MAJOR. Two MINOR and four NIT findings go to the backlog as follow-up tasks (handoff to dt-workspace), among them that one test does not assert the start of the second stall.

Not checked: no build, test run or mutation check ran.
