+++
by = "dt-office"
at = 2026-12-22T19:26:22Z
+++

Automatic review of commits 0ae8e02f, 6fd1bea2, 5cde7977 and 4d099002 by a fresh code-reviewer agent. The layout of fit::widths and fit::fitted is correct at narrow widths, cuts are made by display width, the relayout cannot keep a stale layout, and ColumnBox::draw uses FocusMark::Title as the task asks. The machine of the review has no cargo, so nothing was built or run.

1. Minor, tui/wsmux/src/board.rs:424-431 and :321-326: a sideways turn of the wheel no longer scrolls by whole columns. Board::view sets scrollview::Steps { columns: width } to tasks board-column-width, and since 0ae8e02f the columns have different widths. At 80 columns with an empty "to do" of 11 cells, one turn moves 36 cells, 25 cells into "in progress", so its title is out of sight. This contradicts DES-0029 and the changelog fragment ("Scrolling across moves by whole columns"). The test the_wheel_turned_sideways_scrolls_the_board_a_column_across passes only because its first column is 36 cells wide, and 0ae8e02f removed its check that the next column comes into sight. Fix: handle wheel_across in the board through Board::scroll, which moves between column starts, and test it with a first column of another width, asserting that the next column's corner is at the left edge.

2. Minor, tui/wsmux/src/tasks.rs, the assertions that 4d099002 added at about 3408-3420: the preview test compares only the styles of the three top-left corners. The task's defect 3 was the left side and the frame below the title, and the acceptance "only the colour of its title marks the selected column" is not asserted in the preview (TST-17, TST-38). Fix: at both widths compare corners, sides and bottom edge across the boxes, and assert that only the selected column's title differs from its frame.

3. Minor, board.rs:565-572 and fit.rs:148-235: no test resizes a filled board (the path that server.rs:807-809 runs at each resize, keeping the marks), and no test uses a double-width character; the helper shown counts title.len() in bytes. Fix: a test that fills the board, marks a card, fits it to 95 and then 200 and asserts the widths, places and the kept mark; a fitted case with a CJK title cut at an odd room; shown uses text::width.

4. Minor, board.rs:15-17, :408 and :424-425: three comments still describe columns of one fixed width (code-comments). Reword them.

5. Nit, fit.rs:24 and :47: NARROWEST is never the larger value of the max; remove it or state what it guards. TITLE_FRAME and SIDES repeat the layout of dt-shared's border::draw_edges; a comment that names it as the source helps.

Remarks on pushed commits, which no later commit can change: the subject of 4d099002 has 73 characters, over 72; the subject of 6fd1bea2 claims more than the change does; the body of 0ae8e02f states that a scroll across moves by whole columns and omits the replaced test of DT-WORKSPACE-TASK-0159.
