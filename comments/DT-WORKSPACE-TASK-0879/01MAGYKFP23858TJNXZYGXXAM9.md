+++
by = "dt-office"
at = 2026-12-23T07:59:40Z
+++

Automatic review of DT-WORKSPACE-TASK-0879, commit 818a09c7, by a fresh code-reviewer agent. Disposition: send back. The refusal of another task's commit exits 1 and writes nothing, a later commit of the task's own is recorded after the audit, and a valid close (by ID, by old_id, without Refs:, of another repository) still passes; the tests are component tests without sleeps or a real clock. DES-0026 0.218 matches _index.yaml and INDEX.adoc.

- MAJOR cli/taskctl/src/task.rs:928 (closing_of) and :971 (refuse_unrelated_commit): Closing::LaterCommit does not check whether the task is released. View::work_delivery (lib/taskctl-core/src/view.rs:1345) and state_with (view.rs:1221) decide Released only from t.front.commit. Scenario: task A released in tag v1.2 with c1; a later fix c2 on next has `Refs: A`; `taskctl task close A` without --commit records c2, exits 0, and A turns from released into done on next, leaves the release that delivered it and shows as work waiting for review in the next release. Before the change this was refused. The same applies when the member's release has started or the review is approved. DES-0026:2476 and MAN-0014:10251 state the behaviour without released tasks. Refuse LaterCommit with exit 1 and a message naming the delivering tag when the state is Released, and refuse or define it when the release has started; state the rule in DES-0026 and MAN-0014; add a component test in which a released task refuses a later commit and stays released.
- MINOR task.rs:982 with refs_of_commit (about :940): the check reads only the Refs: lines, and a `git revert X` commit has none (for example 84124d448, 0a053d35c), so a revert of another task's commit passes through refs.is_empty() and still closes the task, while the release review attributes it to X's tasks (release/review.rs:56-77, release/linked.rs). A Reapply of the task's own commit is refused as a later commit, though the review counts it as the task's own. Resolve the IDs as the review does, with refers_to() after the chain of "This reverts commit" lines, and add tests for both.
- NIT task.rs:1146: a commit of another repository is not checked on a close but must list the member's task on a later commit; state the difference in DES-0026 and MAN-0014 or treat both paths alike.
- NIT audit.rs:95 and task.rs:971: two unrelated &str values passed as a tuple; use named parameters or a small struct.
- NIT tests/component_taskctl_tasks.rs:2141-2268: no test covers the changed refusal of task_commit without --commit (task.rs:834).

Ran: check_commit_message.py (exit 0), prose-lint --changed 818a09c7~1 (exit 0). Not run: cargo, the tests, the mutation check.

Reviewed up to: 818a09c7205c4d882ea24c2b8acf640a2873d08f
