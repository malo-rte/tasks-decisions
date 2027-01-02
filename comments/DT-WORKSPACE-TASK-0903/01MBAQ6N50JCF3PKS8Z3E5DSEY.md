+++
by = "dt-office"
at = 2027-01-02T08:10:35Z
+++

Automatic review of DT-WORKSPACE-TASK-0903 (commit 6dedd721) by the lead dt-office, with code-reviewer (with project-security-review) and document-reviewer in fresh agents. One MAJOR finding sends the task back.

- MAJOR `docs/design/DT-WORKSPACE-DES-0028-workspace-daemon-socket/DT-WORKSPACE-DES-0028-workspace-daemon-socket.adoc:1915`: the protocol rule still reads "The event `work` of the product follows each change of a `state`, a `session` or an `unacknowledged`". DES-0027 0.159 (2225-2228) and the code (`Keeper::assess` in daemon/workspaced/src/work.rs compares the whole `Places`, `placed` and `started` included) also send the event when a member's place or started task changes, and wsmux depends on it: DES-0029:10061-10064 shows the start of a task at once, and `place_words` and `WorkView::places_in_use` read `started`. A daemon built to DES-0028 alone could skip the event, and wsmux would then show "works, no task started" and a wrong count of places in use, against the acceptance that wsmux agrees with `wsctl work show`.
  Remedy: write "...each change of a `state`, a `started`, a `session` or an `unacknowledged`", add a revision row 0.125 (with the version in the document, docs/_index.yaml and docs/INDEX.adoc), and add a conformance case in which the event `work` follows the start of a task by a member that already has a place (the component test `the_start_of_a_task_by_a_member_with_a_place_sends_the_event_work` exists).

The MINOR and NIT findings of both reviews go to a follow-up handoff and do not block the task.

The code review found no MAJOR finding: the acceptance is met, the protocol change is versioned (33) and an older client is refused at HELLO, the assignment keeps the rule of 54b2cf5e, and no authorization changed. `cargo nextest run -p workspaced -p workspaced-proto -p wsmux --offline` passed 1606 of 1606 (3 skipped); `cargo nextest run -p taskctl -p wsctl --offline -E 'test(work)'` passed 61 of 61. docs-librarian validate, render --check and prose-lint passed.

Reviewed up to: 6dedd721c6dd230f8cf201ed4071434ed0a2dfb3
