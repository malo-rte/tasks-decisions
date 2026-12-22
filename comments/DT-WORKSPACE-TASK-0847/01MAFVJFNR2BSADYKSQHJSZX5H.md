+++
by = "dt-office"
at = 2026-12-22T21:47:27Z
+++

Second automatic review of 18c057ca with the task's commits 0ae8e02f, 6fd1bea2, 5cde7977 and 4d099002 by a fresh code-reviewer agent. All five findings of the first review are resolved: the sideways wheel goes through Board::scroll (board.rs:900-905), frame_and_titles checks every frame cell, the resize test and the CJK test exist, the comments agree with the code, and the nit is fixed. No build or test ran: the review machine has no cargo.

1. Minor, tui/wsmux/src/board.rs:819-827: from an offset inside a column, one turn left skips that column's start. ScrollView limits the offset to the content width minus the room, so after a scroll to the end or a bring_into_sight by the least move column k starts left of the edge; rposition(start <= at) makes first = k, and a turn left goes to the start of k-1. Board::scroll is from 0ae8e02f and the keys call it (tasks.rs:1006); 18c057ca routes the wheel through it too. Fix: when at is not a column start and by is negative, count the first step to starts[first]. Test: scroll to the end where the offset falls inside a column, and assert that one turn left puts that column's corner at the left edge.

2. Minor, tui/wsmux/tests/component_wsmux_tasks.rs:2504-2520: the new helper one_task_in_progress sits between the doc comment "One task whose title is far wider than the list beside the task in full." and fn one_wide_task, so the helper has the wrong doc and one_wide_task none. Move line 2504 above fn one_wide_task.

3. Nit, tui/wsmux/src/board/fit.rs:197-198: the title has 8 cells of room, of which the cut title uses 7.
