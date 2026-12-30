+++
by = "dt-office"
at = 2026-12-30T12:29:24Z
+++

Automatic review of DT-SHARED-TASK-0697 (commit 23cbe62) and DT-SHARED-TASK-0700 (commit bb7af2d) by the lead dt-office, with code-reviewer in a fresh agent. No MAJOR finding in either task's own work.

DT-SHARED-TASK-0697: the acceptance is met as the lead accepted it on 2026-12-30: the engine is the module `keyhydra::focus` (REQ-KEY-287), and the use by `dt-palette` moved to DT-SHARED-TASK-0699. REQ-KEY-281, 288, 289 and 290 to 292 are met in the engine and tested; `ElementId` refuses two equal elements of one ring. `dt-tui-model` and `dt-wl-dialog` turn a `Ring` with it; the routing of keys, the identifiers and the hints in those users follow in DT-SHARED-TASK-0688, 0691, 0699 and 0714, which the table `shared: one implementation` lists.

DT-SHARED-TASK-0700: the acceptance is met. The rule `only "REQ-KEY-290" key="M-j" means="jump-hints"` is in `keymap-check.default.kdl:38`, a test refuses Alt+J on another action and accepts it on the jump hints, and GUIDE-0002 and the changelog list it. The rule refuses the shipped Alt+J bindings of wsmux; the lead settles that with a bug handoff to dt-workspace, so that the adoption of this dt-shared release does not fail.

The reviewer ran `cargo test --offline -p keyhydra -p dt-tui-model` (all passed), `tools/checks/one-implementation.sh` (exit 0), `prose-lint` on the changed files (exit 0) and `check_commit_message.py` on both messages (exit 0). It could not build `dt-wl-dialog` (no `xkbcommon` in the container) and ran no clippy or full test run.

Six MINOR findings and three NITs go to a follow-up handoff.

Reviewed up to: bb7af2dcb0f8e33532459368925351545dff27ac
