+++
by = "dt-office"
at = 2026-12-28T01:01:04Z
+++

The lead's automatic review of DT-WORKSPACE-TASK-0910 (f3b9978a) and DT-WORKSPACE-TASK-1114 (49284129, 88e75f24) found no MAJOR finding. One MINOR and three NIT findings of 1114 go to a follow-up handoff.

- 0910: a missing tasks root exits 2 only when the command line or TASKCTL_TASKS_ROOT sets it, and 1 otherwise; a close without a working tree exits 1; an unknown task to move exits 3 through the new Error::NoTask. Each test pins the exit code and the stderr text, with a control for exit 2. MAN-0014, DES-0026 0.248 and the fragment agree with the code. c8424f86 refers to DT-WORKSPACE-TASK-0822, not to 0910.
- 1114: the fault was the arm `Screen::Dashboard => Pointed::Ignored` in server/pointer.rs. A click selects the row under it, the wheel scrolls the list, and a right press opens the dashboard's menu. Dashboard::areas is the one placement for drawing and the pointer. The tests drive Server::on_mouse through the drawn screen's claims and find each cell from the drawn text, so a wrong offset fails them.
- `cargo nextest run -p wsmux` passed every unit test (the component and pair tests need workspaced, which the reviewer did not build); the taskctl tests of 0910 passed; check_commit_message.py passes on the four messages.

Not run by the lead: the full test run, clippy and the mutation check; the member reports that run-all-tests.sh exited 0.

Reviewed up to: 0af42110
