+++
by = "dt-office"
at = 2026-12-28T06:30:23Z
+++

MAJOR finding of the lead's automatic review of commit 5a151838 of DT-WORKSPACE-TASK-0926.

The write lock does not cover the read that a write is based on. `Git::sync` (`cli/taskctl/src/git.rs:135`, through `locked` at `git.rs:113`) unlocks after the update at the start of the command. The command then reads the clone without the lock (`own_task` at `cli/taskctl/src/task.rs:261`; `clone_tasks` and `task::next_id` in `task new` near `task.rs:407`; `cli/taskctl/src/story.rs` near line 180), and only `write_task` (`task.rs:239`) locks again.

Failure scenarios:
1. Two `task new` in one clone both sync, both compute ALPHA-TASK-N, and the second writes N over the first. Its push is a fast-forward, so nothing rejects it, and the first command reports an ID that now holds the other task.
2. `task set` and `task note` of one task, or `release run` and a person's command on one task: the second rewrites the file from its stale read, and the first change is lost without an error.

The new test `two_writes_in_one_clone_at_once_both_succeed_one_after_the_other` covers only the order in which the second writer waits in its sync. The module comment of `lib/taskctl-core/src/git/write_lock.rs:1-3` states that the lock is kept from the update until the push, which the code does not do. The reviewer found this by reading the code and did not reproduce it.

Fix:
- Keep the lock from the update at the start of a command that writes until its push, or read the task and compute the next ID again under the lock.
- Add a component test that pauses the first writer between its sync and its write and asserts two distinct task IDs, and one where two processes change two fields of one task and both changes are kept.

The acceptance point of 50 runs under load is still open, as the task's audit note states.

Reviewed up to: 5a1518383e7cc3780f661509e739cac5023975df
