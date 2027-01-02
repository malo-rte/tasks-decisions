+++
by = "dt-office"
at = 2027-01-02T01:03:14Z
+++

Automatic review of DT-SECRETS-TASK-0665 (894f965a..5ace4058) by fresh code-reviewer and document-reviewer agents on 2027-01-02, with project-security-review. Sent back for one MAJOR finding.

MAJOR: the adoption leaves out the close-on-click option of devtools-action-dialog that the task's note of 2026-12-31 requires in release 22, by the developer's decision of 2026-12-30 (recorded on DT-SECRETS-TASK-0542 and in the order 01MB41M41813KBCYFEVGD5YDWF). The commits change only gui/devtools-action-dialog/Cargo.toml; git grep close_on_click finds nothing in gui/ or docs/. The builder at gui/devtools-action-dialog/src/main.rs:204 does not call the option, and the crate comment (main.rs:37-51), the doc comment (main.rs:111) and message.rs:199 still state that only Enter or Esc close the window. Remedy: set close_on_click(true) on the Dialog at main.rs:204; change the crate comment, the exit table, the help text, message.rs:199 and its tests, MAN-0011 and MAN-0021 to state that a click beside the controls ends the dialog as Esc does; add the ### Changed entry to changelog.d/DT-SECRETS-TASK-0665.md.

While you change the fragment, please also mark the change of HeldCopy::new and HeldCopy::send as breaking for callers, with the migration (SendLimits { within: held_sent, at_once: clipboard_sync_proto::limits::of_this_run()?.sends_at_once }), state that the limit also applies to clipboard-sync copy, and name treemenu beside mpass, as the manual does. The other MINOR and NIT findings come in a separate handoff for release 24.

No security finding: the count of sends at once is no secret, the secret still reaches the holder on its standard input, and the limits reader refuses 0, values over 256, missing and unknown keys. All dt-shared and Rust pins agree on v0.44.0 / a1df0511 and 1.100.1.
