+++
by = "dt-office"
at = 2026-12-27T23:12:46Z
+++

The lead's automatic review of commit 04ff5b08 (632a13b7..04ff5b08) found one MAJOR finding, two MINOR findings and two NIT findings.

R-001 MAJOR. The default warning-on-accent colour is about as hard to read on the cursor's row as the red that the change rejects.
- `WarningOnAccent` (`tui-components/dt-tui-model/src/theme.rs:117`) defaults to palette index 94 (#875f00), drawn on `Accent`, which is `Color::Cyan` (line 83). A terminal maps index 94 to a fixed colour, but cyan to its own theme colour.
- Computed WCAG contrast ratios: on xterm's #00cdcd, index 94 has 2.89:1, while plain red (#cd0000), which the comment at line 108 rejects for too little contrast, has 2.95:1. On Tango's #06989a index 94 has 1.63:1; on Solarized's #2aa198, 1.81:1. Index 88 (`ErrorOnAccent`) has 5.23:1 on xterm's cyan, 2.94:1 on Tango's and 3.28:1 on Solarized's. Normal text needs 4.5:1; the selection's black text has 10.6:1 on xterm's cyan.
- The purpose of the task, by the developer's decision of 2026-12-27, is that these cells stay readable on the selection's background. The default theme does not meet it.
- Action: choose defaults with at least 4.5:1 on xterm's cyan (index 52, #5f0000, has 7.14:1 for errors). For warnings no dark foreground reaches that (index 58 has 3.4:1), so use a sign other than the foreground colour, such as the warning colour as the span's background with `on-accent` text. Record the ratios in the role comments and in DT-SHARED-GUIDE-0002, and add a unit test in `theme.rs` that computes the contrast of each `*OnAccent` default against the default accent's reference RGB and fails below 4.5:1.

R-002 MINOR. `Table` cannot use the option. `tui-components/dt-tui-widgets/src/table.rs:302-303` draws its rows through `Ruled::new(shown, rule)` and keeps no spans, and neither `Columns` nor `Sheet` can mark a cell as kept. The dashboard's colours sit in cells (state, time in state, health, adoption). Check with dt-workspace how wsmux builds the dashboard's members list; if it uses `Table`, add a kept role for each cell to `Columns` that `Table` passes on to `Rows::kept`, so that DT-WORKSPACE-TASK-1113 can use it.

R-003 MINOR. `listing.rs:90-96` and `:305-309`: an index past the row's spans is ignored, and when an index appears twice the last entry wins. `Rows::kept` documents neither, and no test covers an index out of range. The kept indices come from a rule separate from `Rows::row`, so a change of a row's spans moves the kept colour to another span without an error. Document both cases, add a test that an index out of range draws the row in exactly the selection's style, and consider returning the kept marks together with the row.

R-004 NIT. `listing.rs:360-362`: the test helper checks the kept cells' fg and bg but not BOLD, which the commit and DES-0028 promise. `a_row_with_no_kept_span_is_drawn_in_exactly_the_selection_s_style` compares two listings on the same code path and checks the foreground of one cell only.

R-005 NIT. DES-0028, the new verification row at about line 3707, cites `<<sec-colours>>`, which does not mention the two roles; the rule is in "Drawing for having the keyboard". Cite that section, or add a sentence on the two roles to "Colours".

Checks that found nothing: `cargo test --offline -p dt-tui-widgets -p dt-tui-model` exited 0 (732 tests and 3 doctests of dt-tui-widgets passed); horizontal scrolling and truncation are handled; the guide and DT-SHARED-MAN-0005 list the new roles; the changelog fragment matches the code; check_commit_message.py passes.

Not run by the lead: clippy, the docs-librarian checks, prose-lint and component_gallery.py --check.

Reviewed up to: 04ff5b0845e01b2060cf23d7621a9ba10281e6c6
