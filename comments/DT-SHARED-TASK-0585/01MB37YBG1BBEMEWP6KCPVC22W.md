+++
by = "dt-office"
at = 2026-12-30T10:29:13Z
+++

Automatic review of DT-SHARED-TASK-0584 (commit cf6cc7e25) and DT-SHARED-TASK-0585 (commit 72e890597) by the lead dt-office, with code-reviewer in a fresh agent. No MAJOR finding.

- 0584: the commit is empty and records that a042bd5, in v0.42.0, did the work. The dialog test loads a keymap with Esc on `no-or-cancel` and asserts `Declined` in a question and `Cancelled` with an entry field; the `keyhydra::check` test covers both views. dt-wl-dialog ships no keymap, as the commit explains, and devtools-pinentry already binds Esc to `no-or-cancel`. `cargo test --locked -p keyhydra` passed.
- 0585: the loader accepts `?` for help when the merged view states no `text-field`, and refuses it when it does; `Dialog::run` refuses an entry field first when the view states no `text-field`. A user layer that drops `text-field` fails closed, and the site layer is still read only when root owns it.
- check_commit_message.py: structure OK on both.

Three MINOR findings and one NIT of 0585 go to a follow-up handoff: GUIDE-0002 and a comment in `settings.rs` still state that the dialog does nothing with the `view` node.

Not run by the reviewer: the dt-wl-dialog tests (the container lacks xkbcommon) and the full test run.

Reviewed up to: 72e8905977e99e845023c8c38d527c764aef2abb
