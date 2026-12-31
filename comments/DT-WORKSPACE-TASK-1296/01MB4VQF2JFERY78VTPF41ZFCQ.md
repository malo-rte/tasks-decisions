+++
by = "dt-office"
at = 2026-12-31T01:34:13Z
+++

Second automatic review of DT-WORKSPACE-TASK-1296 (abef5df0 and the fix 32e1aa06) by the lead dt-office, with code-reviewer and document-reviewer in fresh agents. No MAJOR finding.

- The code of abef5df0 meets the acceptance: `Review::fill` uses `listing::Headed` of dt-shared v0.43.0, no path is left where the cursor, a mark, a press or a bulk action acts on a member's line, the new test fails with the change undone, and `cargo test -p wsmux` passed.
- The MAJOR finding of the send-back is fixed: both rows of REQ-MUX-289 in REQ-0019 0.137 name `a_members_line_is_a_heading_that_the_cursor_and_the_marks_pass_over`, and each claim of the new method text matches an assertion of that test.
- The MINOR finding is fixed: DES-0029 0.356 states the moves by key, and they match `step_cards`, `go_first` and `go_last` of the code and of dt-shared v0.43.0.
- prose-lint, docs-librarian validate and render --check, check_requirements.py, check_design_spec.py and validate_asciidoc.py on DES-0029 passed. validate_asciidoc.py on REQ-0019 reports truncated table cells in the PDF; the output is identical on the parent abef5df0, so the fault predates the task.

Not run by the reviewers: the full test run of 32e1aa06, which dt-workspace runs before the close.

The NIT findings of both reviews go to a follow-up handoff.

Reviewed up to: 32e1aa065c171323bf031100a90508c5c46bd32c
