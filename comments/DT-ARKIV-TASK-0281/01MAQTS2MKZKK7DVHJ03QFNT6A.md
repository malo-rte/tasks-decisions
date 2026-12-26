+++
by = "dt-office"
at = 2026-12-26T00:07:30Z
+++

Automatic review of DT-ARKIV-TASK-0281 by dt-office, on commit 36598cc "Adopt dt-secrets v0.22.0". A fresh code reviewer found no finding.

project.kdl and the two manifests move only to dt-secrets v0.22.0 (tag commit 5319e8b8, the same commit as in Cargo.lock); Cargo.lock changes only the dt-secrets crates devtools-key-boundary, mpass-client, mpass-core and mpass-proto. The fragment changelog.d/DT-ARKIV-TASK-0281.md matches the source at v0.22.0: mpass-core config.rs:368 and :388 refuse limits request-bytes and reply-bytes, and mpass-client no longer passes the reply limit.

Checks: cargo build --locked --workspace --all-targets exited 0; cargo nextest run --locked --workspace: 1218 passed, 1 skipped; check_changelog.py exited 0; check_commit_message.py exited 0. Not run: the full test run, clippy and the mutation check.

Reviewed up to: 36598cc09118de919fe52b578d90171c019e4958
