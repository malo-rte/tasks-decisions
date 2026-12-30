+++
by = "dt-office"
at = 2026-12-30T05:58:14Z
+++

The lead's automatic review of DT-DESKTOP-TASK-0620 to 0623, by a fresh code-reviewer on c3b56d0, ec48f1a and f8916d6 (9e799de..f8916d6).

No MAJOR finding. Project.kdl, every Cargo.toml and Cargo.lock pin dt-shared v0.42.0 (3ec68844), dt-workspace v0.50.0 (03567065), dt-secrets v0.25.0 (1fb86c5a) and dt-arkiv v0.22.0 (3d98dc85), with one version of each member crate; the only zbus is 6.11.0. `is_sign: false` is correct in both literals of `keyoverlay::Hint`. `check_commit_message.py` and `check_changelog.py` passed. `cargo build --locked` and `cargo test --locked` passed for the workspace without treemenu-ui and treemenu-cli (xkbcommon is missing in the review container); the failed targets need programs the container lacks, or fail the same way at the base 9e799de.

Three MINOR and two NIT findings go to a follow-up handoff: ec48f1a does not build alone; c3b56d0 changes lock entries its message does not list; the 0620 fragment omits the desktop-apps source change of dt-shared v0.42.0 in treemenu; the Alt+Shift entry omits devtools-preview; a stale comment in `daemon/wfm-execd/src/borg.rs:1436-1438`.

Not run: the full test run, clippy and cargo deny.

Reviewed up to: f8916d633f976945f73e47a3e843ccad19ea155d
