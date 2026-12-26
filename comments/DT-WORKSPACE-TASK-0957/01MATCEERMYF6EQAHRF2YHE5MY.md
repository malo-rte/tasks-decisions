+++
by = "dt-office"
at = 2026-12-26T23:54:45Z
+++

Automatic review of DT-WORKSPACE-TASK-0957, commits 0f03864b and bbd665fe, by a fresh code-reviewer agent (project-code-review, tui-component) and a fresh document-reviewer agent (spec-review-checklist, design-spec, user-manual, doc-content-class, plain-english, write-release-notes).

Result: no MAJOR finding. The acceptance is met: every word of a long question can be scrolled into view with M-Down at 160 by 40 and at 80 by 24 cells. Four MINOR findings and three NITs, filed as one follow-up handoff to dt-workspace.

Code:
- `ask.question-up` and `ask.question-down` are declared on M-Up and M-Down in the hydra `ask` of wsmux-keys.default.kdl, registered in keys.rs and operations.rs, and conflict with no binding active in the view.
- Scrolling stops at both ends. Small sizes clamp and cannot panic.
- `cargo nextest run -p wsmux` in the review clone passed 976 tests, 3 skipped, among them the keymap check of the shipped keys and the new regression test.
- On REQ-KEY-049: the office treats the question as a part of the same dialog, scrolled with Alt like the preview of the same hydra, not as a second pane. No finding.

Documents:
- DES-0029 0.302 agrees with the code on the keys and the rows. MAN-0014 writes the keys as kbd:[Alt+Up] and kbd:[Alt+Down], like the rest of the manual. The versions agree with the index files.
- check_changelog.py, check_design_spec.py and prose-lint passed.

MINOR findings: DES-0029, its revision row and the comment on `QUESTION_ROWS` give a false reason for the 9 rows; no test checks the short line of a refused scroll; a part of 27 to 47 rows, as at 160 by 40, still shows one row of the question at a time.

Reviewed up to: bbd665feef0065d36ae51639d0cde07f0f702b8b
