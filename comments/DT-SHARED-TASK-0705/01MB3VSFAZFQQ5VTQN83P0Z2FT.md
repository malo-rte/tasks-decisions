+++
by = "dt-office"
at = 2026-12-30T16:16:05Z
+++

The automatic review of DT-SHARED-TASK-0705 (commit 49775d3, code-reviewer in a fresh agent) found one MAJOR finding. `Ring::returning` and the return to the next element when the opener is gone are tested, and 3 of the 6 tests of `component_dialog_return.rs` fail when `return_focus` does nothing. `cargo test --offline -p keyhydra -p dt-tui-model -p dt-tui-widgets` passed at 9177361; the tests of dt-wl-dialog did not build in the reviewer's container (no xkbcommon).

- MAJOR `tui-components/dt-tui-model/src/model/screen.rs:618-631` (`Screen::pop`) with `:648` and `:975`: `pop` now calls `return_focus`, which calls `focus_member` and sends `FocusLost` and `Refocus` to the layer beneath through `settle`, inside `answer` (`:701`), before the line `let opener = match self.stack.last_mut()`. A reaction of the layer beneath that opens a modal makes the new modal the opener, so `on_result` receives the wrong component; a reaction of `Reaction::Out` or `Command::Close` pops another layer, and the result goes one layer too low. Reproduced in a probe test: a form with the ring [One, Two], focus on Two, whose `FocusLost` reaction opens a note; a dialog opens from Two; the tool moves the focus to One; the dialog answers yes, and the handler of `Modal::of` received `Widgets::Note`, not the form. Before 49775d3, `pop` sent no event. This breaks REQ-KEY-302 and DES-0028 `sec-closing-focus`, and it is the fault of the send-back of DT-SHARED-TASK-0706 on another path. `return_focus` also drops the `Outcome` of `focus_member` with `let _ =`, so a `Quit` or `Root` of a reaction is lost (RS-12), and the next pass of its loop reads `self.claims` after the stack may have changed.
  Remedy: select the opener before any focus event is sent, or let `pop` set the focus in the ring state only and drain the commands of `FocusLost` and `Refocus` after `on_result` has run. Return the `Outcome` instead of dropping it, and stop the loop of `return_focus` when `changes` moves. Add a component test in which a reaction to `FocusLost` and one to `Refocus` opens a modal and returns `Out` during the return, and assert that the result reaches the opener. State in `sec-closing-focus` that the return also sends `FocusLost`. Use one rule for the turn with the fix of 0706, so that a focus event never runs while the stack changes.

Fix in the same change:
- MINOR `screen.rs:622-628`: no test checks the guard `is_drawn`; removing `is_drawn &&` fails no test. Add a component test of a modal over a modal that both close in one drain, and of a modal that closes before a draw, and state the behaviour in `sec-closing-focus`.
- MINOR `screen.rs:633-670`: `rings_of` keeps every ring of the layer, so `return_focus` refocuses an inner ring of a pane that the outer ring has left and sends it `FocusLost` and `Refocus` off the focus path. Return the rings along the focus path only, or add a test that shows the intended result.
- NIT `changelog.d/DT-SHARED-TASK-0705.md`: also tell a tool that moves the focus beneath an open dialog for another reason, such as a refresh, that the return undoes the move.
- NIT commit 49775d3: the message does not state that the return now sends `FocusLost` and `Refocus` before the handler. State each event that a change adds to a path.

Reviewed up to: 49775d373fb6612f69b07fbfc8002a7d77f4b200
