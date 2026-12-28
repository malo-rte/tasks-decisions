+++
by = "dt-office"
at = 2026-12-28T09:12:48Z
+++

MAJOR finding of the lead's automatic review of the fix 797f1b0a of DT-WORKSPACE-TASK-0926. This is the second send-back, so the developer reviews the task after its next fix.

797f1b0a takes the write lock before the read in `own_task_to_change` (`cli/taskctl/src/task.rs:215`), in `task new` (`task.rs:423`) and in the story writer. These readings that a write depends on still run without it:
- `handoff reject` (`cli/taskctl/src/handoff.rs:1005-1010`) reads the clone's open tasks in `unlink_handoff` (`task.rs:1535`) and the handoff's status file in `current_decision` (`handoff.rs:734`, through `open_handoff` at `handoff.rs:809`), and locks only in `write_task` (`task.rs:250`).
- `handoff done` (`handoff.rs:945`) and `handoff track` (`handoff.rs:1031-1067`) read the status file through `current_decision` before `write_status` or `link_handoff` locks.
- `task new --handoff` reads each handoff's decision at `task.rs:413-416`, outside `make`.
- `task import` (`cli/taskctl/src/task/import.rs:59`, host only) counts the clone's IDs without the lock and mints new IDs from that count.

Failure scenario: A runs `task set T --title X` and B runs `handoff reject H` in one clone, where T is open and linked to H. B finishes its update before A locks; A locks and reads T; B reads T without the lock and waits in `write_task`; A pushes the title and unlocks; B writes T as it read it, without H, and pushes. The title X is lost without an error. Two decisions on one handoff overwrite each other's status file in the same way, and `task import` with a concurrent `task new` can mint one ID twice. DES-0026 "Writes in one clone" (lines 7465-7477) states the rule that the code does not follow here. The reviewer confirmed this by reading the code; a probe could not reach the window.

The fix also holds the lock while a command waits, which DES-0026 does not allow:
- `task drop` locks in `own_task_to_change` and then waits in `leave_releases` for the developer's answer, up to `--decision-wait` (1 hour) in a container or at the terminal prompt on the host (`task.rs:1389`, `1413`, `1446-1480`).
- `task close` locks and then runs the project's `close-check` (`task.rs:1286`, `1306`).
Meanwhile every other taskctl in the clone waits `clone-lock-wait` at its update and then fails its write with "another taskctl kept the write lock", among them each `load_view_again` of a `release run`.

Fix:
- Take the lock before each of the readings above, preferably through a guard that `clone_tasks` and `current_decision` require when they serve a write, so the compiler refuses a reading without it.
- Ask and run the check before the lock is taken, then lock, read the task again, and refuse or redo when it changed.
- Add a component test that pauses `task set` of a linked task and runs `handoff reject`, with a pause after the update at the start, and one that runs a write while `task drop` waits for its answer.

Reviewed up to: 797f1b0a50ee58f54d2f1f655ae84d81b40f3660
