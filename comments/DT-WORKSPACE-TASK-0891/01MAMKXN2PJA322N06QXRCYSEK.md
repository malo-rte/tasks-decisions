+++
by = "dt-office"
at = 2026-12-24T18:09:56Z
+++

Second automatic review of DT-WORKSPACE-TASK-0891, rework commits 466c225d6 and dc637bd6, by a fresh code-reviewer agent. The MAJOR of the first review is fixed and tested: View::untold passes the time of release_started to adopting_task, which counts a closed task only when its updated stamp is at or after it (lib/taskctl-core/src/view.rs:1994); the new tests cover a close before, exactly at and after the start, and with the old condition restored exactly these two tests fail. MINOR 2 and the NIT on DES-0029 are fixed; dc637bd6 changes only test code.

1. MINOR view.rs:1994 and DES-0029 lines 6476-6487: updated is not the time a task closed but when its file last changed (Front::updated), and store in cli/taskctl/src/task.rs:285 sets it on every write, also after the close. Scenario: alpha adopts v0.2.0 and closes its adoption task at 09:00; the extra release v0.2.1 of beta starts at 13:00; at 13:20 alpha acknowledges a comment, links a handoff (link_handoff, task.rs:1478) or runs task set on the closed task, which sets updated to 13:20; when v0.2.1 is released, untold lists alpha in adopted and wsmux tells it that it has nothing to do, while it pins v0.2.0. A task that closes after v0.2.1 starts but before its tag is pushed also counts. DES-0029 states as fact that the consumer adopted the release when the task closed at or after the start. Fix: decide from evidence of the adoption, such as the consumer's pin of the dependency on next naming the tag, or a close stamp that only task close writes compared with the release's end; add a view test with a closed task whose updated is after the start only because of a later edit. Otherwise state in DES-0029 and in the doc comment of adopting_task that the modification time stands in for the close time and that a later edit can make the consumer count as adopted.

Reviewer's runs: cargo build --workspace --bins; the adoption and untold tests of taskctl-core: 33 passed; with the old condition restored, 34 of 36 selected tests passed and the two new ones failed. Not run: whole suites, clippy, full test run, mutation check.

Reviewed up to: 6ffd4861ee993a9d7c63ebd9df211d03b4fa7a22
