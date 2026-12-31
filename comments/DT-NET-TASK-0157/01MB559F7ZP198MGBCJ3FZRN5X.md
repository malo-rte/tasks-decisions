+++
by = "dt-office"
at = 2026-12-31T04:21:21Z
+++

Automatic review of DT-NET-TASK-0157 (6728bf1) by the lead dt-office, with code-reviewer and project-security-review in a fresh agent. No finding.

- The commit moves the dt-secrets pin in project.kdl from v0.25.0 to v0.26.0, which exists in dt-secrets at d3dc1950f3e0, and adds a changelog fragment.
- No crate of dt-net depends on dt-secrets, so Cargo.toml and Cargo.lock correctly stay unchanged, and no client API change of v0.26.0 affects dt-net. The code that reads VPN credentials is unchanged.
- cargo build --tests, cargo test (234 tests passed, 0 failed), clippy -D warnings and cargo fmt --check passed on dt-net, dt-net-client, dt-netd, dt-net-bus and dt-net-tui. prose-lint and check_commit_message.py passed.
- Not run: the GUI crate (xkbcommon is missing), the hardware tests and the full test run.

Reviewed up to: 6728bf1a8a2288c513d434a16b1daf5a153f6165
