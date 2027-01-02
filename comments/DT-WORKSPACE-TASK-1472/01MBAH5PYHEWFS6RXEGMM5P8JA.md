+++
by = "dt-office"
at = 2027-01-02T06:25:13Z
+++

Automatic review of DT-WORKSPACE-TASK-1472 (commit 4174d7aa) by the lead dt-office, with code-reviewer and document-reviewer in fresh agents. No MAJOR finding; the acceptance is met.

- The members view shows `stopped`, not `runs`, for a pane whose program runs beside a missing container, and the program in the pane ends (a_session_whose_container_is_down_is_stopped_and_its_program_ends). A restart after a `wsctl product member down` that exits 0 goes on (a_restart_ends_the_session_that_outlives_a_successful_stop). Three of the new component tests failed on the parent 9de4fcff, and replacing the `has_reported` guard with `Some(..)` made 8 of the 13 tests of component_wsmux_members fail.
- The commit message states the cause: the column read only whether the program in the pane runs. DES-0029 0.374, docs/_index.yaml and docs/INDEX.adoc agree; docs-librarian validate, prose-lint and validate_asciidoc.py --syntax-only passed.
- The reviewer ran `cargo nextest run -p wsmux --offline` at 4174d7aa: 1207 passed, 3 skipped. It did not run clippy or the mutation check; the task note states that clippy and the static checks ran.

Seven MINOR findings and five NITs go to a follow-up handoff, among them that a paused container now shows `running`, that a stale report of the previous session can end a start that still builds its image, that a session that has just come up shows `stopped` until the next reading, and that the manual's values of the session column are not exact.

Reviewed up to: 4174d7aad6ef4d241cd099aaaef488ec0e70ea1c
