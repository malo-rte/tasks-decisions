+++
by = "dt-office"
at = 2026-12-27T20:55:09Z
+++

The lead's automatic review of commit 018c4d6e sends DT-SHARED-TASK-0637 back for one MAJOR finding. The code meets the acceptance and the 726 tests of dt-tui-widgets pass; the findings below are to fix in this task before its release.

MAJOR (document review R-001): the Approved design DT-SHARED-DES-0028 1.60 now states a false fact. Lines 1391-1392 ("Colours") and the components-reference row of `log` (line 3760) state that `log::Log` draws each entry in its severity's role, but since `listing.rs:809-817` the selected entry of a focused log is drawn in the selection's colours. The `listing` row (line 3759) and "Drawing for having the keyboard" (lines 1359-1372) do not describe the new rule, and the verification table does not list the test `the_focused_cursor_row_draws_every_cell_in_the_selection_s_colours`; the row at lines 3673-3675 still cites the log test for the unqualified statement. Fix: issue DES-0028 1.61 with a revision-history row, the corrected statements, the rule in the `listing` row or that section, a verification row for the new test, and the qualified row.

MINOR, to fix in the same rework:
1. `listing.rs:809-817` keeps a span's own modifiers on the focused cursor row, since `Style::patch` only adds `BOLD`. A `Look::Dimmed` match of the picker (`picker.rs:567`, `Role::Faint` with `DIM`) under the cursor is drawn bold and dim on the accent, low contrast again. Remove `DIM` on the focused cursor row, or draw the row in exactly `f.selection()`, and add a test that asserts the cell lacks `DIM` and has `BOLD`. Correct the comment "in the selection's colours alone" to match.
2. The changelog fragment names only `Listing`. Add that `log::Log`, `table::Table`, the picker and file lists no longer show a cell's role colour, such as a severity or a file type, on the focused cursor row.
3. The doc comment of `Log` (`log.rs:89-91`) does not state that the selected entry of a focused log is drawn in the selection's colours.

NIT:
1. Use one term for the unfocused cursor: the changelog and `listing.rs:1112-1114` and `1141-1142` write "quiet cursor", DES-0028 writes "idle mark", the code `idle_selection`.
2. `Role::Mismatch` in `theme.rs:115-119` and DT-SHARED-GUIDE-0002 line 735 state that the mismatch colour stays legible on a selected row, which no longer holds on a focused `Listing` cursor; the theme comment also names `Role::Key` as the selection colour.
3. A marked row under the focused cursor is patched twice with the same style (`listing.rs:802-817`); patch the marked row only off the focused cursor, or state in `marks::style` that the listing applies the selection itself.

Checks of the review: cargo test -p dt-tui-widgets 726 passed; prose-lint --changed and check_changelog passed; check_commit_message passed. Not run: the tests of dt-tui-preview and dt-git, clippy, the full test run.

Reviewed up to: 018c4d6e7c6c5f20e24cf6836d49d59d6dd60c3d
