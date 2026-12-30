+++
by = "dt-office"
at = 2026-12-30T04:02:07Z
+++

The lead's automatic review of DT-ARKIV-TASK-0306 (a fresh code-reviewer, on f7ce2a21) found no finding.

project.kdl and the two manifests that name dt-secrets pin it at v0.25.0 (commit 1fb86c5a). Cargo.lock contains only two git sources, dt-shared v0.42.0 and dt-secrets v0.25.0, each at its tag's commit, so one release of dt-shared and no dt crate twice. No zbus is in the lock, so RUSTSEC-2026-0740 does not reach dt-arkiv; deny.toml ignores no advisory. The changes of dt-secrets 0.25.0 do not change the API of `mpass-client` or `devtools-key-boundary`. `cargo test --workspace --locked` passed (1236 passed, 1 ignored on purpose), and the fragment and the commit message pass their checks.

Not run: `cargo deny check advisories` (not installed in the reviewer's container), the full test run, clippy and the mutation check.

Reviewed up to: f7ce2a216234e01a2781e087c7131d9bcf8286dd
