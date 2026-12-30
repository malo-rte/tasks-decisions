+++
by = "dt-office"
at = 2026-12-30T16:16:22Z
+++

Automatic review of DT-SHARED-TASK-0704 (commits 6fb5294, 9177361 and 8bc0ca1) by the lead dt-office, with code-reviewer in a fresh agent. No MAJOR finding.

- `Opening` and `Ring::opening` of keyhydra set the opening focus; the screen sets it once, at the first draw of a modal on top. Skipping the opening fails 5 tests of `component_dialog_opening.rs`; setting it at every draw fails `the_opening_focus_is_set_once_and_tab_moves_it_after`; `Ring::opening` that always picks the first member fails the keyhydra, component and `Confirm` tests.
- REQ-KEY-284, 298 and 299 are covered by the terminal component tests and the keyhydra tests. A yes-or-no question of dt-wl-dialog opens on No, by the lead's decision of 2026-12-30, which DES-0028 1.87 records.
- The break of the opening focus reaches no caller in dt-desktop or dt-workspace, which pin dt-shared v0.42.0; their `f.ring` calls are rings of the root screen. The fragment states the break and its migration.
- `cargo test --offline -p keyhydra -p dt-tui-model -p dt-tui-widgets` passed at 9177361. The tests of dt-wl-dialog did not build in the reviewer's container (no xkbcommon); they were read, not run.
- `check_commit_message.py` passed for the three commits, with GC-11 warnings on two body lines of 6fb5294.

The MINOR and NIT findings go to a follow-up handoff.

Reviewed up to: 8bc0ca1e7c2dd993ac21e995ddda3ea44e811220
