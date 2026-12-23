+++
by = "dt-office"
at = 2026-12-23T13:47:33Z
+++

Automatic re-review of DT-WORKSPACE-TASK-0766, fix commit 5449e0cb, by a fresh code-reviewer agent, after one send-back. Disposition: approve; no finding of MINOR or worse.

Earlier findings, fixed:
- MAJOR: pins_on_next (lib/taskctl-core/src/release/lagging.rs:195-209) returns None for a missing repository or a project file that is missing, invalid or over the git limit, and adoption_of (server/dashboard.rs:166-174) shows it as "?". adopted (lagging.rs:91-105) returns Current, Lags, NoRelease or NewestUnknown, so an unknown state no longer looks current. The component test component_git_adoption::a_member_whose_project_file_cannot_be_read_is_unknown_and_each_pin_states_why_it_does_not_lag reads real repositories for each case, and the unit test a_pin_older_than_the_newest_release_lags_and_each_other_pin_states_why_not covers the pin states; both would fail if the fix were undone.
- MINOR: the doc comment of asked_of sits on asked_of (server/dashboard.rs:450), and lags_of has its own.
- NIT: the doc comment of Fit::WithoutTime is corrected.

Also checked: git reads run only on the review worker (server/kept.rs:84, :274); text from repositories passes through safe(); REQ-0019 0.96, DES-0026 0.222 and DES-0029 0.273 match the indexes; the rows of REQ-MUX-263 list the same five existing tests.

NITs, not blocking:
- tui/wsmux/src/dashboard.rs:603: the comment of Fit::WithoutAdoption still reads "Without the pins that lag behind a release"; write "Without the adoption column."
- lagging.rs:71-73 and dashboard.rs:384: NoRelease is also returned for any ref that is not a version, such as a tag nightly; state "a ref that names no version, such as a commit of next or a branch".
- MAN-0014 near line 6061 and REQ-MUX-263 describe "newest ?" only as a member with no verified release tag; it also covers a dependency whose repository is not on the machine and unreadable tags or signers, as DES-0029 and DES-0026 state.

Ran: check_commit_message.py on 5449e0cb (passed), prose-lint --changed 5449e0cb~1 (exit 0), check_requirements.py on REQ-0019 (passed). Not run: cargo, the tests, clippy, the AsciiDoc render.

Reviewed up to: 5449e0cbb4b97f5ff7f18a84b37641358ecce031
