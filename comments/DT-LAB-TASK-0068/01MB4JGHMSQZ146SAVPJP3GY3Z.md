+++
by = "dt-office"
at = 2026-12-30T22:53:09Z
+++

Automatic review of the adoption of dt-shared v0.43.0 (1576e0079) by the lead dt-office, with code-reviewer in a fresh agent. No MAJOR or MINOR finding.

- Every pin of dt-shared in `project.kdl` and the manifests is at v0.43.0, and no older tag is left.
- Cargo.lock locks every dt-shared crate at 1576e0079; `cargo tree --offline --locked -d --workspace` shows no second copy of a dt-shared crate.
- Of the locked dt-shared crates only dt-chars (nine icon constants removed, none used) and dt-cli (a started pinentry receives `DEVTOOLS_YUBIKEY_SIM_DIR`, no pinentry started) changed; no crate that reads `tui.default.kdl` is linked, and dt-timing did not change, so no package needs `dt-settings` for this release.
- dt-net: `packaging/nix/git-sources.nix` states 1576e0079 and its source hash matches `nix hash path` of the tag's tree.
- `cargo check --offline --locked --workspace --all-targets` and `cargo test --offline --locked --workspace` passed for both; `check_commit_message.py` passed.

Reviewed up to: e395fe140112f7527ace040b4098ffc614c32152 (one NIT about the dependency comment of project.kdl, older than the commit, is no follow-up)
