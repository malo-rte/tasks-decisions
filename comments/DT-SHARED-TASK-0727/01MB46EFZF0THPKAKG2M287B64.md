+++
by = "dt-office"
at = 2026-12-30T19:22:19Z
+++

Second automatic review of DT-SHARED-TASK-0727 (a94da3b, da803dc and fix a8670cc) by the lead dt-office, with code-reviewer in a fresh agent. No MAJOR finding. The dt-wl-dialog and dt-egui part is split to DT-SHARED-TASK-0758 (release 22).

- The MAJOR of the send-back is fixed: `ScrollView::bring_into_sight` (`scrollview.rs:393-397`) sets the reveal, and `settle` applies the new public `Viewport::revealing`. wsmux's `Board::turn` (`board.rs:768`) and `Board::select` (`board.rs:610`) replace `focus_on` with it, as the fragment states. Removing the reveal fails both new `scrollview::tests`.
- The fragment lists the three `Addressed` matches, the two sysview tests and the wfm test with their actions, and the wsmux migration.
- `revealed` is recorded only when the stack did not change, and the rustdoc of `Frame::view` and `Addressed::ScrollTo` states that a view follows `ScrollTo`. The new tests cover the `Outcome` of a reaction, no `ScrollTo` after a stack change, a view that ignores `ScrollTo`, the x axis, and a press in each corner; each removal checked fails a test.
- The extra fix (each view asked at the place the inner scrolls put the element) is correct and fails a test when reverted.
- The lead's rule holds for the stack; `draw` returns the outcome.
- `cargo test --offline -p keyhydra -p dt-tui-model -p dt-tui-basics -p dt-tui-widgets` passed 1409 tests. dt-wl-dialog did not build in the reviewer's container (no xkbcommon); dt-shared reports that it passed on `next`.

The MINOR and NIT findings go to a follow-up handoff.

Reviewed up to: a8670ccbcc7e9839fc6ce9bbfa6cb8922e90f72e
