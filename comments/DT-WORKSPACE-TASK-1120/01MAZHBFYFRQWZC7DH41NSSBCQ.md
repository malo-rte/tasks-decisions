+++
by = "dt-office"
at = 2026-12-28T23:56:43Z
+++

The lead's second automatic review of DT-WORKSPACE-TASK-1120 (fix commit 60297e0f) found one MAJOR finding. A fresh code-reviewer agent and a fresh document-reviewer agent reviewed the fix. Both findings of the first send-back are resolved by the acceptance lines: every card shows the start of its title at width 60 with 22-cell IDs, and a sent-back card puts its review state after its title.

1. MAJOR `tui/wsmux/src/board/fit.rs:151-195` (`board::fitted`): at the column width of 60 that the task reports, the cards lose the marks that REQ-MUX-170 requires. With 22-cell IDs and the member `dt-workspace`, `room` is 57 cells and the front `DT-WORKSPACE-TASK-0980  P1  dt-workspace` is 40, so `free` is 15; `title_least` is 19, so `notes_width` is 0. No card then shows its notes:
   - a waiting card no longer shows `waits for DT-WORKSPACE-TASK-1115`;
   - a done card no longer shows `to review`, `approved` or `no commit on next`, or who reviews it;
   - in to do, `Keep the rows in line (by the lead, waits for a fix)` is cut to `Keep the rows …`, so a sent-back card looks like one never started.
   A second fault: the notes are aligned as columns before the cut, so a card with no reviewer starts with blanks the width of the reviewer column, and `text::ellipsize(note.trim_end(), notes_width)` keeps only those blanks and the ellipsis. In a done column with a card `for the lead` / `to review` and a card `approved`, the approved card shows `   …` at width 75 and still shows blanks and `…` at width 90. The reviewer reproduced both results with a Python copy of `fitted`, not with the Rust code.
   The new test `every_card_of_every_column_shows_the_start_of_its_title_at_width_60` checks only the titles, the level and the member, so it passes.
   Fix: give each card a short state mark that is never cut, in a cell of its own after the member (for example `back`, `rev`, `ok`, `wait`, `paused`), and let the long notes drop first. Cut each note cell on its own, not the joined and padded line. Add a test at width 60 with 22-cell IDs that checks, on the same rows as the title check, that a sent-back card, a waiting card, a card to review and an approved card can be told apart. Update DES-0029 and MAN-0014 where they describe the cells.

The MINOR and NIT findings of both reviews go to a follow-up handoff after the approval. This is the second send-back, so after the fix the developer reviews the task, after the lead's automatic review.

Not run: the build and the tests, because the lead's offline cargo cache lacks dt-shared v0.40.0.

Reviewed up to: 60297e0f73835d6233f2f38d6a6bbe47cffec5e5
