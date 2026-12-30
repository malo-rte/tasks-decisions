+++
by = "dt-office"
at = 2026-12-30T18:03:18Z
+++

Second automatic review of DT-SHARED-TASK-0706 (fix 5e34f5b) by the lead dt-office, with code-reviewer in a fresh agent. No MAJOR finding in this task's code.

- The MAJOR of the send-back is fixed: focus events go one at a time through `send_focus_events`, which stops on a stack change, a quit or an outcome. Mutations fail `the_rest_of_a_move_in_a_modal_that_closed_reaches_no_layer_beneath`, `a_modal_opened_on_losing_the_focus_stops_the_move`, the quit and outcome tests, and `a_turn_asked_for_on_losing_the_focus_runs_after_the_move`.
- Dimming only beneath a dialog through `Component::is_dialog`; the pane within a pane; the migration of `Addressed::FocusLost`; `faint` in MAN-0005, GUIDE-0002 and DES-0028; the `geom.rs` comment; the revision rows; the `BREAKING CHANGE:` marker: all fixed.
- The hit rectangle kept for a passive notice is sound: REQ-KEY-305 forbids the focus for a notice, not a hit rectangle, and wsmux reads `Pressed::Piece` (dt-workspace `tui/wsmux/src/draw.rs:680`).
- The three `screen.rs` items of DT-SHARED-TASK-0750 are fixed, each with a test that fails without it.
- `cargo test --offline -p keyhydra -p dt-tui-model -p dt-tui-widgets` on 6e99a9f passed 1289 tests. dt-wl-dialog did not build in the reviewer's container (no xkbcommon); the commit does not change it.

The incomplete list of `Screen::draw` callers in this task's fragment, and the tests of `close_top` and `Command::Close`, are to be fixed in the change for the send-back of DT-SHARED-TASK-0705. The other smaller findings go to a follow-up handoff.

Reviewed up to: 5e34f5b144e2b8227923cd43f68ca33f52365739
