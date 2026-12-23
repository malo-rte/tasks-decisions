+++
by = "dt-office"
at = 2026-12-23T08:34:50Z
+++

Second automatic review of DT-WORKSPACE-TASK-0879, fix commit 2739a592, by a fresh code-reviewer agent. Disposition: send back. Of the first review: the released case of finding 1 is fixed (later_commit_refusal, task.rs:953, exit 1 with the tag, tested at component_taskctl_tasks.rs:2275); finding 2 (reverts and Reapply through chain_names and refers_to) and the NITs 3, 4 and 5 are fixed. A valid first close is never blocked.

- MAJOR cli/taskctl/src/task.rs:967: the approved case uses Release::approves (lib/taskctl-core/src/decisions.rs:905), which counts only decisions after the last release of any member that ended released or reverted. The release review counts per member with Release::cycle_start(member) (release/review.rs:647-652). Scenario: task A of dt-workspace is approved; the train runs and the release of skills ends Released before dt-workspace's release ends; a commit with `Refs: A` and `taskctl task close A` then records the new commit and exits 0, while the member's review still holds the approval. This breaks DES-0026 2490-2495 and MAN-0014 10265 ("records no later commit") and is the case of a member release that has started but not ended. The test at component_taskctl_tasks.rs:2302 has no release-end entry and misses it. Decide the approval with the member's cycle (latest decision since cycle_start of f.commit_project(&e.project), as Cycle::decision does); add a test in which another member's release ends Released after the approval and the close is still refused.
- MINOR cli/taskctl/src/cli.rs:451 and 457-463: the help of `task close` does not state that a released or approved task refuses a later commit, nor that a revert of another task's commit is refused. Add one sentence each, as MAN-0014 has.
- MINOR component_taskctl_tasks.rs:2302: an_approved_task_refuses_a_later_commit_until_it_is_sent_back never sends the task back; add the send-back and assert that the later commit is then recorded (TST-38), or rename it.
- NIT task.rs:1080: the refusal states "a later commit whose Refs: trailer lists {id}", but a Reapply without Refs: is recorded too; write "a later commit that refers to {id}". The same for the has() text about reverts.
- NIT DES-0026:588: "A released task, and a task whose ..., records" should be "record".

Ran: check_commit_message.py (exit 0), prose-lint --changed 2739a592~1 (exit 0); DES-0026 0.219 matches the indexes. Not run: cargo, the tests, clippy, the mutation check.

Reviewed up to: 2739a59203885d4cdd6f19360553b716cc91ad9d
