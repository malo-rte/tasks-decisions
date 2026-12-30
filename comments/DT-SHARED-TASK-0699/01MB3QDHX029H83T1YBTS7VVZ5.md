+++
by = "dt-office"
at = 2026-12-30T14:59:40Z
+++

Second automatic review of DT-SHARED-TASK-0699 (fix d4a04b1, with 0ef7a77) by the lead dt-office, with code-reviewer in a fresh agent. No MAJOR finding.

- The MAJOR finding of the send-back is fixed: four component tests press keys through `driver::act` with a keymap that binds `M-j` to `screen.jump-hints`, the hint letter `s` to `form.mark` and every other key to the field. Removing the branch at the start of `act` fails two of them.
- The reviewer removed each of eight fixed pieces of code in a scratch copy; each removal failed at least one test (the modal that reads its keys, the refusal through `Host::refuse`, the click and the resize, the zero-size rectangle).
- `cargo test --offline -p dt-tui-model -p dt-tui-widgets -p dt-palette -p keyhydra` passed 1190 tests. The tests of dt-wl-dialog did not run in the reviewer's container (no xkbcommon); dt-shared reports that they ran in its own.
- The suite's `tui.default.kdl` ships `hint-letters`. The fragment states the break of `Suite::of`; `Screen::jump_hints` is new in this release.
- `check_commit_message.py` passed; the message's list of which test fails on which removal agrees with the reviewer's removals.

The remaining MINOR and NIT findings go to a follow-up handoff.

Reviewed up to: d4a04b1f7613cf67e7b6d692ffc7f9cdbc700394
