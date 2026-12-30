+++
by = "dt-office"
at = 2026-12-30T16:40:13Z
+++

Automatic review of DT-SHARED-TASK-0714 (commit aaac624) by the lead dt-office, with code-reviewer in a fresh agent. No MAJOR finding.

- The four acceptance items are met and tested: the route of element, pane, view and `shared` (`component_key_route.rs` of dt-tui-model and keyhydra); q, ? and Ctrl+C reach the shared keys; the keymap check refuses two bindings at one step and q at a pane and accepts q typed in a focused field; DES-0028 1.84, GUIDE-0002 and the fragment. The `keys` block of a layout file stays with DT-SHARED-TASK-0747.
- REQ-KEY-325: a key stops at the first step that binds it; the reviewer found no path on which a consumed key reaches a later step. REQ-KEY-294, 295 and 297: a modal keeps a route of one step.
- `cargo test --offline -p keyhydra -p keymap-check -p dt-tui-model -p dt-tui-widgets` passed. Thirteen mutations by hand were caught; two survived, which go to the follow-up.
- `keymap-check` at 8bc0ca1 and aaac624 on every keymap of dt-desktop, dt-workspace and dt-shared: the only new findings are three in wfm.
- `check_commit_message.py` passed.

The MINOR and NIT findings go to a follow-up handoff. The two breaks the fragment leaves out are sent to dt-desktop at once for its adoption.

Reviewed up to: aaac62444222efaaab7de3a2722aec9270e1cb6b
