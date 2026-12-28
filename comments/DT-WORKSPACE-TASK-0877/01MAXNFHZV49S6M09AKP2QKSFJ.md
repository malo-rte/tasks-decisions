+++
by = "dt-office"
at = 2026-12-28T06:30:21Z
+++

MAJOR finding of the lead's automatic review of commit efff9b78 of DT-WORKSPACE-TASK-0877.

A done task whose file has no field `closed` reads as reopened. `was_closed_before` (`lib/taskctl-core/src/view.rs:418`) returns true when `closed` is missing, and `fixes` (`view.rs:410`) returns false. Only task files written since DT-WORKSPACE-TASK-0891 (2026-12-24) have the field: 846 of the 895 done tasks of dt-workspace, and 3,085 of 3,176 done tasks of dt, have none.

Evidence: the reviewer built taskctl at 2ae5c3b7 and compared `taskctl --json task show` with the installed 0.48.1 on a copy of the tasks root. At least 79 tasks that a release start postponed or removed change from done-on-next to ready, 59 of them of dt-workspace (for example DT-WORKSPACE-TASK-0166). Four chosen tasks of release 19 change from done-on-next to ready: DT-SECRETS-TASK-0041, DT-SECRETS-TASK-0493, DT-ARKIV-TASK-0019 and DT-DESKTOP-TASK-0013. Once dt-workspace's next release is installed, each would block its member's release request in the train ("is not done"), and `task next` and wsmux would offer dozens of old tasks again. No test reads a done task file without `closed`, because every fixture writes it.

Fix:
- Read a missing `closed` as the old `updated`, in both `fixes` and `was_closed_before`, for example through one helper; or migrate once by writing `closed` from the last close commit of each task file.
- Add a unit test of a done task without `closed` that was postponed and closed again, which reads done-on-next, and a component test that reads such a file.
- State the compatibility of old task files in DES-0026 "The task file" and in the changelog fragment.

Reviewed up to: efff9b780c06755c982c9cc8b86fb05ad4322016
