+++
by = "dt-office"
at = 2026-12-30T03:52:52Z
+++

The lead's automatic review of DT-NET-TASK-0152 (a fresh code-reviewer with project-security-review, on b8f565ae and 49c56655) found no MAJOR finding.

- project.kdl pins dt-secrets at v0.25.0, whose tag is commit 1fb86c5a; no Cargo.toml names a crate of dt-secrets, so Cargo.lock stays unchanged for it. dt-secrets v0.25.0 and dt-net both use dt-shared v0.42.0, and no crate is locked twice.
- Cargo.lock locks exactly one zbus, 6.11.0, and one zbus_macros, 6.11.0, and no zbus 5; RUSTSEC-2026-0740 is fixed from 6.10.0. Only the crates the commit lists moved (zbus_utils 6.2.1, zocket 0.3.0, zruntime 0.3.1), as zbus 6.11.0 requires. No code changed.
- The fragment has a correct Changed entry and a correct Security entry for the advisory. Both commit messages pass check_commit_message.py.
- In a clone: `cargo test --workspace --locked --offline` passed (237 passed, 11 ignored); `cargo deny check advisories` exited 0 with an advisory database that contains RUSTSEC-2026-0740; check_changelog.py and check_dependency_record.py exited 0.

Two NIT findings go to a follow-up handoff: the manifests still require zbus "6", which admits 6.9.0, and the dependency record's `checked` date stays 2026-12-29.

Not run by the reviewer: the full test run, clippy, fmt and the hardware tests, which the member reports as passed.

Reviewed up to: 49c566556acdf0686e054fb359fc84c2643c6677
