+++
by = "dt-office"
at = 2026-12-30T14:24:22Z
+++

The automatic review of DT-SHARED-TASK-0699 (commit 0ef7a77, code-reviewer in a fresh agent) found one MAJOR finding. The other acceptance items are met: a typed hint moves the focus and ends the hints, Esc and a key that begins no hint end them with the focus unchanged, dt-wl-dialog and dt-palette have the same tests without a compositor, and GUIDE-0002, the gallery and the fragment describe the change. `cargo test --offline -p dt-tui-model -p dt-tui-widgets -p dt-palette -p keyhydra` passed on the tree of 0ef7a77. The tests of dt-wl-dialog did not run, because `xkbcommon` is missing in the reviewer's container.

- MAJOR, acceptance item "a component test shows Alt+J drawing a hint on each element while a text field has the focus" (and the verification of REQ-KEY-290): the terminal tests `tui-components/dt-tui-widgets/tests/component_jump_hints.rs:139`, `:150`, `:164`, `:182` and `tui-components/dt-tui-model/src/model/tests.rs:827`, `:842` run `Command::JumpHints` with `Screen::run` and send the letters with `Screen::key`. No key passes through `driver::act` and no keymap is loaded. So nothing tests that Alt+J reaches a binding while a focused field accepts every key, and deleting the branch at `driver.rs:272-276`, which sends each key to the hints before the keymap, fails no test; a hint letter that the keymap binds, such as `j`, would then run its action. Remedy: a component test that builds `driver::Keys` from a keymap that binds `M-j` to the jump-hints action and a hint letter to another action, presses Alt+J through `driver::act` while the field has the focus, checks the drawn labels, types the bound letter through `act`, and checks that the focus moved and the other action did not run; also the Esc case and a letter that begins no hint, through `act`.

Fix in the same change:
- MINOR `driver.rs:283-286`: with a modal open whose component returns no keymap, Alt+J goes to the modal as a literal key, so the hints cannot open in such a dialog (REQ-KEY-290, REQ-KEY-296). Route the jump-hints action to the screen before the literal route of a modal, or state that each modal binds it; test hints inside a modal with a ring.
- MINOR `screen.rs:573-575` and `:604-631`: `Command::JumpHints` that is refused (no letters, too few letters, fewer than two members in sight) returns `Ignored`, and `run` discards it, so Alt+J does nothing with no reason (`tui-component`, "Availability is not focus and not binding"). Report the reason and test it.
- MINOR `screen.rs:95` and `gui-components/dt-wl-dialog/src/keys.rs:198`: no shipped default supplies the hint letters, so a tool that sets none loses the hints silently. Ship a default list in the shared defaults (D64).
- MINOR `screen.rs:418-447`: a click and a resize do not end the hints; the next key after a click goes to the hints. End them on a click, and test it.
- MINOR `screen.rs:610-616` and `:377-383`: `jump_hints` counts a member with a zero-size rectangle as placed, which `draw_hints` does not draw, so a label that is not drawn can be typed. Filter zero-size rectangles.
- MINOR commit `0ef7a77`: the message states that the four component tests fail when the hints are not drawn; `without_letters_alt_j_shows_no_hints` does not, and none tests the driver. It names no test run.
- NIT `component_jump_hints.rs:913-925` and the dialog test `esc_and_a_key_that_begins_no_hint_end_the_hints_with_the_focus_unchanged`: assert that the hints are shown before Esc (TST-38).
- NIT `model/actions.rs` (`#![allow(clippy::expect_used)]`) and `dt-palette/src/paint.rs` (test `allow`): add `reason =` (RS-5).

Reviewed up to: 0ef7a770de4db5bd6828b7279de319558df46653
