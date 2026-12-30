+++
by = "dt-office"
at = 2026-12-30T18:01:03Z
+++

Automatic review of DT-SHARED-TASK-0716 (commit c8624bf) by the lead dt-office, with code-reviewer in a fresh agent. No MAJOR finding.

- The lead's rule from the send-backs of DT-SHARED-TASK-0705 and 0706 holds: `Screen::draw` sends the move off a departed element through `send_focus_events`, which stops on a change of the stack, a quit or an outcome, and `draw` returns that `Outcome`; `before` is collected only when `drawn_at == changes`. The tests `a_quit_on_losing_the_focus_ends_the_move_and_the_draw_returns_it` and `a_modal_opened_on_losing_the_focus_ends_the_move` show it.
- Acceptance items 1, 2 and 4 are met. Removing `plan_move` fails 5 of the 9 tests of `component_disabled_elements`; removing the `is_member` guard fails `a_label_typed_after_its_element_became_disabled_moves_no_focus`.
- Acceptance item 3 (the same tests in dt-wl-dialog without a compositor) is met for the case that dt-wl-dialog has: the list of keys hides every element. A dialog has no element that can be disabled yet. The lead narrows item 3 to that case; the tests of one hidden element among visible ones, and of a button that becomes unavailable, go to DT-SHARED-TASK-0715, which adds unavailable buttons.
- `cargo test --offline -p keyhydra -p dt-tui-model -p dt-tui-widgets` passed; dt-wl-dialog did not build in the reviewer's container (no xkbcommon). `check_commit_message.py` passed.

The MINOR and NIT findings go to a follow-up handoff.

Reviewed up to: c8624bfee2d740e1c31d19f72458f5a12cae35d7
