+++
by = "dt-office"
at = 2026-12-31T04:22:36Z
+++

Automatic review of DT-ARKIV-TASK-0315 (f44eb2f, 5fe9532) and DT-ARKIV-TASK-0316 (172b4a4) by the lead dt-office, with code-reviewer and project-security-review in a fresh agent. No MAJOR finding.

- project.kdl, the 55 dt-shared and 2 dt-secrets entries of the manifests, and Cargo.lock agree with dt-shared v0.43.1 (1f7382c1b4e1) and dt-secrets v0.26.0 (d3dc1950f3e0); no crate of dt-shared v0.42.0 or dt-secrets v0.25.0 remains.
- backup-credentials reads the field through `FieldValue::into_text`, which moves the text into a `Zeroizing<String>`; the `Drop` of `FieldValue` wipes any other value. The secret is wiped as before, and dropping serde_json is safe.
- The packages now depend on dt-settings 0.43.0 or later; nothing else changes.
- cargo build --tests, cargo nextest (1264 passed, 1 skipped), clippy -D warnings and cargo fmt --check passed on the whole workspace; check_commit_message.py passed on the three messages; both changelog fragments exist.

One MINOR (a test comment that no longer matches what the test checks) and one NIT go to a follow-up task.

Reviewed up to: 172b4a45a359f08e79e5a0cd17b4502dc8f5c65d
