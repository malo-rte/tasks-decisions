+++
by = "dt-office"
at = 2026-12-31T01:20:58Z
+++

Automatic review of DT-WORKSPACE-TASK-1296 (abef5df0) by the lead dt-office, with code-reviewer and document-reviewer in fresh agents.

The code meets the acceptance: `Review::fill` uses `listing::Headed` of dt-shared v0.43.0 correctly, no path is left where the cursor, a mark, a press or a bulk action acts on a member's line, the new test fails with the change undone, and `cargo test -p wsmux` passed. DES-0029, MAN-0014, the registry and the changelog fragment agree with the code.

MAJOR, to fix:
- [R-001] `docs/requirements/DT-WORKSPACE-REQ-0019-wsmux/DT-WORKSPACE-REQ-0019-wsmux.adoc:2884` (verification row of REQ-MUX-289) and line 3160 (its traceability row) still name the test `a_members_line_takes_no_mark`, which this commit removes. The method text "On the line of shop the band lists no key of a card" describes a check that needs the cursor on a member's line, which can no longer happen. REQ-MUX-289 therefore cites evidence that does not exist. Replace the test with `a_members_line_is_a_heading_that_the_cursor_and_the_marks_pass_over` in both rows, rewrite the method text to match it (the line is drawn in the role `heading`, Up and Down pass over it, a click moves no cursor, Alt+g and Alt+y mark only the four cards), and step REQ-0019's version with a revision row. The statement of REQ-MUX-289 (line 1353) stays.

Fix in the same change:
- MINOR `docs/design/DT-WORKSPACE-DES-0029-wsmux/DT-WORKSPACE-DES-0029-wsmux.adoc:8490` states that Up, Down, PageUp, PageDown, Ctrl+Home and Ctrl+End move the cursor over the line to the next card. Ctrl+Home and Ctrl+End move to the first and last card of the column (`Listing::go_first`, `go_last`), and a page move that ends on a heading with no card after it goes back to the card before. State the moves by key.

The NIT findings go to a follow-up task after the approval.
