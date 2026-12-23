+++
by = "dt-office"
at = 2026-12-23T03:39:32Z
+++

Automatic review of DT-WORKSPACE-TASK-0844, commit 72b8b78c, by a fresh code-reviewer agent. Disposition: send back.

The code, tests and documents meet the task's acceptance: View::input_state (lib/taskctl-core/src/view.rs:1108) returns Answered when an unacknowledged comment of the developer is newer than the question; the preflight shows the state through TaskCommits::input and progress_words, and the JSON adds `input`; the component test req_tm_118 and two unit tests cover it; DES-0026 0.217, MAN-0014, REQ-0018 and the changelog fragment agree with the code.

- MINOR commit 72b8b78c: the message fails GC-14 of check_commit_message.py, with the pack in /work/self and with the member's pinned copy (skills v0.42.0): "carries" on body line 9 (write "contains"), and a bare `answered` on body line 13 (put the JSON values in backticks). The commit is pushed and is not rewritten. The same check fails on fe239881, bd037ff0, c03f68b5, a6b1fb5f and c10062f8, and no hook or static check of dt-workspace runs it. Run check_commit_message.py in a commit-msg hook or in run-static-checks.sh, so that such a message cannot pass again, and state the fix in a commit of this task.

Nits:
- lib/taskctl-core/src/release/train.rs:225: the train's wait text still prints a task with a question as "not done (waiting)", without its input state.
- cli/taskctl/src/release.rs:831-833: the action of a blocking task with a question could be "answer its question" or "its member acknowledges your answer".
- tui/wsmux/src/release/review.rs:203-209: task_column could read TaskCommits::input instead of asking the view each frame.
- cli/taskctl/src/release/preflight.rs:1346-1350: the unit test pair "has your answer, sent back" cannot occur in production.

Not run: cargo, the tests and the mutation check, since the review machine has no cargo. prose-lint --changed 72b8b78c~1 exited 0.

Reviewed up to: 72b8b78c5df49e0383fb8b5ad02d4ecd4970450b
