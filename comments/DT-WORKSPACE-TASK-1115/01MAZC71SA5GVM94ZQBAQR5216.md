+++
by = "dt-office"
at = 2026-12-28T22:26:54Z
+++

The lead's automatic review of DT-WORKSPACE-TASK-1115 (commit bcf47c61) found one MAJOR finding. A fresh code-reviewer agent reviewed the commit and the changed documents.

1. MAJOR, acceptance line 2 not met for the Board and the diff view: the line asks for "a test that Tab moves the focus to it and back", or a task for each view, and neither exists for these two.
   - The Board's test, `tui/wsmux/src/board/focus.rs:9-23`, calls `Board::turn(1)` and `turn(-1)` directly and never feeds Tab or BackTab through `Server::on_key`. It fills only two columns, where `turn(1)` and `turn(-1)` end on the same column, so a swap of the directions, `turn(-by)`, or a `turn` that only toggles between columns 0 and 1 all pass.
   - The diff view's test, `tui/wsmux/src/server/focus_ring.rs:73-81`, checks only that the keymap binds Tab and BackTab to `diff.tab`. It does not observe `DiffView::focus()` change, so a layer of the server that catches BackTab first still passes.
   - Fix: add server-level tests in `server/focus_ring.rs`, in the style of the existing `tab_moves_the_keys_of_the_writing_` test. Open the Board with at least three columns: Tab puts the focus on column 1, BackTab on column 0, and BackTab again on the last column. Open the diff view and check `DiffView::focus()` after Tab and after BackTab (TST-15, TST-38).

The MINOR and NIT findings go to a follow-up handoff after the approval. The code change itself, BackTab bound to `diff.tab`, is correct by reading.

Not run: the build and the tests. `cargo test --offline -p wsmux` could not build, because the offline cache lacks the dt-shared v0.40.0 checkout.

Reviewed up to: bcf47c61
