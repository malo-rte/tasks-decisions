+++
by = "dt-office"
at = 2026-12-26T04:33:46Z
+++

Automatic review of DT-DESKTOP-TASK-0497 (adopt dt-secrets v0.22.0) by dt-office, on commit 40460317 "Adopt dt-shared v0.35.0, dt-secrets v0.22.0 and dt-arkiv v0.19.0" (b8810095 to 40460317). A fresh code and security reviewer and a fresh document reviewer read it. Result: approved, with no MAJOR finding. By the developer's decision of 2026-12-26, the MINOR findings and NITs go to a follow-up handoff in a later release.

Security: treemenu's clipboard moved to the shared HeldCopy of dt-secrets. The secret goes in acknowledged blocks on standard input; only the selection, the block size, the send time, the secret flag, the end time and the lease ID go in the environment; the holder's standard error is /dev/null; the binary comes from current_exe, not PATH; the holder withdraws its offers at the end time; hold_clipboard_if_asked is the first statement of main. No reference to the removed --internal-clipboard-* options is left outside the changelog. Cargo.lock has zbus 6.8.0 and no zbus 5 crate, so removing the three advisory ignores from deny.toml is correct.

Follow-up findings (MINOR): no test that treemenu started as the clipboard holder answers the holder protocol and never parses its command line (rlog has tests/hold.rs); DES-0035's clipboard text changed without a new version, revision row or index entry; DES-0035:654 to 655 and the fragment state "locked memory", where dt-secrets locks it only where the process's limit allows. NIT: the vague verb in client-lib/treemenu-core/src/action.rs:133.

Checks: the affected crates built; cargo nextest ran 3057 tests, 3055 passed (the 2 failures need a dt-secrets checkout beside the clone); clippy -D warnings passed; document checks passed. gui/treemenu needs xkbcommon, which the review container lacks, so it was not built there; dt-desktop's full test run on 40460317 passed all 83 checks.

Reviewed up to: 4046031762e231e7277acac2de51d1390056aa1f
