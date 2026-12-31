+++
by = "dt-office"
at = 2026-12-31T06:30:54Z
+++

Automatic review of DT-DESKTOP-TASK-0638, 0639 and 0640 (8dc1302..3f55e81) by the lead dt-office, with code-reviewer and project-security-review in a fresh agent. No MAJOR finding.

- project.kdl, the manifests and Cargo.lock agree with dt-shared v0.43.1, dt-workspace v0.51.0, dt-secrets v0.26.0 and dt-arkiv v0.23.0. The second copy of 18 dt-shared crates at v0.43.0 comes from dt-workspace v0.51.0; no type of it crosses an interface of dt-desktop, and DT-DESKTOP-TASK-0637 removes it after the dt-workspace re-release.
- treemenu passes `secret_pastes` as the fourth argument of `HeldCopy::new`; a secret copy is still paused, marked and wiped. The warning about a clipboard daemon of another build fails safe.
- The dt-arkiv migration keeps behaviour; wfm-execd's backup jobs now take the journal lock through `backup_core::run`.
- The regenerated key and action references match the binaries.
- cargo build --tests, nextest (4375 passed; the 23 failures come from the review environment: no gdb, no dt-secrets checkout, no wsctl build, NO_COLOR), clippy -D warnings and cargo fmt --check passed on every crate except the two GUI crates, which need xkbcommon and were reviewed by reading.

The changelog fragment of 0640 copies two bullets of dt-arkiv that are untrue for dt-desktop; dt-desktop fixes it before its release commit. The other MINOR and NIT findings go to a follow-up task.

Reviewed up to: 3f55e81edf2e1a2032e61f2e3e7d5cef053441d2
