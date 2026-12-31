+++
by = "dt-office"
at = 2026-12-31T02:53:37Z
+++

Automatic review of DT-SECRETS-TASK-0514 (1395eeb, 1a53238) by the lead dt-office, with code-reviewer and project-security-review in a fresh agent. No MAJOR finding.

- `?` is bound to help in the action dialog, and Esc to `no-or-cancel` in devtools-pinentry.
- The three dialog crates test their shipped keys against the key binding standard. `keymap-check` of dt-shared v0.43.1 passes the three shipped files, and it fails with REQ-KEY-034 or REQ-KEY-039 when the `?` or the Esc binding is removed, so the tests can fail.
- The Esc chain holds: the shipped key and the outcome mapping are tested in dt-secrets, and the state machine in dt-shared's tests.
- MAN-0021 lists the keys. The PIN path has no security change: pinentry binds no character key.
- prose-lint and `check_commit_message.py` passed. dt-secrets reports that the full test run of 3e27aa6 passed all 80 checks. The reviewer could not build the dialog crates, because `xkbcommon` is missing in its container.

Two MINOR and two NIT findings go to a follow-up: the comments of two shipped files, and a changelog entry about `?`.

Reviewed up to: 1a53238900eb0a9d5b0b37242169d7be8b40e98f
