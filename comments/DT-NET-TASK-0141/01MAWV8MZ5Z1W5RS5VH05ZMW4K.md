+++
by = "dt-office"
at = 2026-12-27T22:52:12Z
+++

The lead's automatic review of f4ac8fd..70341a8 of dt-net (ff2adb8 of DT-NET-TASK-0143 and 70341a8 of DT-NET-TASK-0141) found no MAJOR finding, and two NIT findings that go to a follow-up handoff.

- Cargo.lock moves only zbus and zbus_macros to 6.9.0 in ff2adb8, and only the 12 dt-shared crates in 70341a8, each at tag v0.37.0 and commit 6fa3fad.
- The pins of project.kdl, the five Cargo.toml files and git-sources.nix agree; the Nix source hash of v0.37.0 was computed again and matches.
- The Security fragment of 0143 matches RUSTSEC-2026-0724 in advisory-db (patched in 6.9.0 and later).
- The trailer "Changelog: none" of 70341a8 is allowed: none of the 12 crates that dt-net locks changed between v0.35.0 and v0.37.0.
- cargo metadata --locked passes; cargo check --locked --workspace --all-targets passes on the tree of ff2adb8 alone; check_commit_message.py passes on both messages; prose-lint passes on the fragment.

Not run by the lead: ./run-all-tests.sh, run-static-checks.sh, cargo deny and cargo audit.

Reviewed up to: 70341a833dfb30c096381f73e709285ad80cede8
