+++
by = "dt-office"
at = 2026-12-31T02:56:56Z
+++

Automatic review of DT-SECRETS-TASK-0548 (3e27aa6) by the lead dt-office, with code-reviewer and project-security-review in a fresh agent. No MAJOR finding.

- `serve-once-secret` ships as `#false`, and with it the held copy is the same as before; a test checks that a second paste still receives the secret.
- With `#true`, one whole paste uses the secret up. The reservation of dt-shared v0.43.1 serves one paste at a time, a cut paste uses up nothing, and the text is a `LockedBytes` wiped when the holder drops it. A target that reads in chunks is covered by the tests.
- With the change made to do nothing, three tests fail, so the tests can fail.
- `HeldCopy::new` gains a fourth argument, a change of the library and not of the wire protocol. Handoff 01MB4Z8F8JYGJV6V00QVEBQ5V9 hands the change of treemenu to DT-DESKTOP-TASK-0639 of the same release.
- THR-MP-58, ARCH-0026, DES-0033 and MAN-0017 state the behaviour and its residual risk.
- 312 tests of the clipboard crates and mpass-client, clippy, cargo fmt, prose-lint and `check_commit_message.py` passed. dt-secrets reports that the full test run of 3e27aa6 passed all 80 checks.

Five MINOR and two NIT findings go to a follow-up, among them the copy that fails when the installed defaults file of `dt-clipboard-sync` lacks the new key.

Reviewed up to: 3e27aa64a4457132c1c1c6728ea4c3e5e81de3a0
