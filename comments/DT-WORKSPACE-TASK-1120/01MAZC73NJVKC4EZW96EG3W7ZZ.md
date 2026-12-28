+++
by = "dt-office"
at = 2026-12-28T22:26:56Z
+++

The lead's automatic review of DT-WORKSPACE-TASK-1120 (commit ec681802) found two MAJOR findings. A fresh code-reviewer agent reviewed the commit, DES-0029 and the changelog fragment.

1. MAJOR `tui/wsmux/src/board/fit.rs:141-167` (`fitted`): a long story, mark or reviewer cell on one card still hides every title of its column. `fitted` pads every cell before the title to the widest value of that cell in the column, with no `max_width`, so one wide cell widens the front of every card. At the reported column width of 60, with 22-cell IDs such as `DT-WORKSPACE-TASK-0980`, the member `dt-workspace` and level P1:
   - In "to do", one card of the story `DT-STORY-0002` makes the front 55 cells wide and leaves 0 cells for the titles.
   - In "waiting", the mark `waits for DT-WORKSPACE-TASK-1115` makes the front 74 cells wide, so every line is cut inside the mark.
   - In "done", one card to review adds `for the lead` and `to review`, so the front is 65 cells wide. This is the original fault in another column.
   The new test `each_card_of_to_do_shows_its_title_with_its_level_and_member_in_line` (`tui/wsmux/src/tasks.rs:4018`) uses 14-cell IDs, the member `shop` and no story, and checks only "to do", so it passes. Fix: keep a minimum share of the column for the title, for example with `Columns::max_width` on the front cells, or by moving the story and the mark after the title when they would leave less than that share. Add a test at width 60 with 22-cell IDs, the member `dt-workspace`, a card of a story, a waiting card with a 32-cell mark and a done card to review, which checks that every card of every column shows the start of its title.

2. MAJOR `tui/wsmux/src/board/fit.rs:70` (`Cells::last`): a card sent back in "to do" shows no part of its title. The text is `"{sent_back}: {title}"`, and the state `by the lead, waits for a fix: ` is 30 cells. With the test's own data, the row at width 60 reads `by the lead, waits for a fix:…`; with 22-cell IDs and `dt-workspace` it reads `by the lead, w…`. Acceptance line 1 asks that every row of "to do" contains its title. The test checks the sent-back row only with the substitute `("SHOP-TASK-0004", "P2", "by the lead, waits for a fix")` (`tasks.rs:4052`), and `changelog.d/DT-WORKSPACE-TASK-1120.md:3` states that every card shows its title. Fix: show a short marker such as `sent back` in a cell of its own, or put the review state after the title, and assert `Store the serial` on the row of SHOP-TASK-0004.

The sanitizing of untrusted text is correct: `on_card` and `waiting_note` pass each field through `safe()`, which is `dt_cli::terminal_safe_line`. The MINOR and NIT findings go to a follow-up handoff after the approval.

Not run: the build and the tests. `cargo test --offline -p wsmux` could not build, because the offline cache lacks the dt-shared v0.40.0 checkout. The widths above are worked out by hand from `fitted`.

Reviewed up to: ec681802
