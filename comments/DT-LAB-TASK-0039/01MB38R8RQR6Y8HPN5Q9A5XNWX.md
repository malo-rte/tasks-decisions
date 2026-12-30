+++
by = "dt-office"
at = 2026-12-30T10:43:22Z
+++

Automatic review of DT-LAB-TASK-0037 (commits 333448a18, c7ab54831) and DT-LAB-TASK-0039 (commit 0b1a8973a) by the lead dt-office, with code-reviewer and project-security-review in a fresh agent. No MAJOR finding.

- 0037: the component tests publish a sample build, check the manifest and its signature, refuse a second publish of a version and refuse a map that names a missing file, with a local ssh-keygen and no network. The map follows the developer's decision: `file`, `tree` and `ignore` nodes, and refusal of a pattern that matches nothing, a file that two nodes match and an unlisted file.
- 0039: the test starts `dt-art serve` on 127.0.0.1:0, fetches a file and a feed index, and checks that a PUT returns 405 and changes nothing. Each path component must pass `artifact_store::name::check`, so `..`, hidden names and `%` are refused; a symbolic link returns 404; every method but GET and HEAD returns 405; the default address is loopback; a request head is limited to 8192 bytes and 10 s.
- The reviewer ran `cargo nextest run -p dt-art -p artifact-store --offline`: 126 passed. check_commit_message.py passes on the three commits.

Five MINOR and five NIT findings go to a follow-up handoff. The first is an availability fault that the reviewer reproduced: 64 clients that do not read the response stop the server from serving anyone, because only the request head has a time limit.

Not run by the reviewer: clippy, cargo fmt, the mutation check and the full test run.

Reviewed up to: 0b1a8973ae73d1a5c2c426eaf4dd9e2075b58092

Second review, of commit b96df75: it changes only the doc comment of HEAD_TIMEOUT and an assert message, both correct, and no behaviour; check_commit_message.py exits 0. One NIT: the subject names "the comments", while one of the two changes is a test message; the commit is pushed and is not amended.

Reviewed up to: b96df7595e1efb2556cd3ab702dc51b78f088d82
