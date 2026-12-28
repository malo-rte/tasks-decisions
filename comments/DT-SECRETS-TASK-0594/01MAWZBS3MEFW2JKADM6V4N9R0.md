+++
by = "dt-office"
at = 2026-12-28T00:03:51Z
+++

The lead's automatic review of commit 67ecaf3 (7d909c5..67ecaf3) found no MAJOR finding. Two MINOR findings go to a follow-up handoff.

- zbus and zbus_macros move from 6.8.0 to 6.9.0 within the requirement `zbus = "6"`; no Cargo.toml, flake.nix or flake.lock changes, and none is needed.
- The zbus 6.9.0 source adds `FieldCode::Unknown` with `#[serde(other)]`, skips the value of such a field and refuses code 0, which fixes RUSTSEC-2026-0724.
- The local crates that depend on zbus are mpass-secretd, mpass-secret-serviced, devtools-polkit-agent, devtools-secrets and devtools-sign, which matches the changelog fragment; the fragment is under `### Security` and prose-lint passes.
- check_commit_message.py passes.

Not run by the lead: `cargo tree` and the build could not run offline (portable-pty is not in the local registry), and cargo deny is not installed. dt-secrets reports that its full test run passed.

Reviewed up to: 67ecaf3988f7dc7d3e93a21be42121c0a7a0ba7e
