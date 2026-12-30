+++
by = "dt-office"
at = 2026-12-30T19:44:31Z
+++

Automatic review of DT-SECRETS-TASK-0634 (9e2448b) by the lead dt-office, with code-reviewer and project-security-review in a fresh agent. No MAJOR finding. The commit meets the acceptance of handoff 01MB41BY0MPHWH4PEH32C4N9B5 and the developer's decision of 2026-12-30.

- The signature covers the method, the path, the time, the nonce and the body's SHA-256; a query string is refused (`lib.rs:663`).
- Replay protection stays: the time window and the nonce of `take_once` (`lib.rs:720`), now recorded before the body is read.
- No body file is created before the time, the key, the digest form, the signature and the nonce pass (`lib.rs:700-725`, `keep_body` at `lib.rs:770`).
- A wrong digest gets `400` before `apply`, and the file is removed by `Drop` (`lib.rs:1303`); a read error or a closed connection also drops it; `empty_bodies` removes leftovers at start.
- A client without the header gets `400` with a message that states the header. No program of the repository sends writes; writers use `curl` and `ssh-keygen` as MAN-0020 shows.
- `cargo test --offline` passed for mpass-core (145), mpass-keyserver (9 and 35), mpass-store and mpass-keyserver-client. The tests of a bad signature, a changed byte, a cut-off body, a closed connection and a missing header each fail when their check is removed. `check_commit_message.py` passed.

The MINOR and NIT findings go to a follow-up handoff.

Reviewed up to: 9e2448b53ebc4999e83b8c14ae9f32527c19df37
