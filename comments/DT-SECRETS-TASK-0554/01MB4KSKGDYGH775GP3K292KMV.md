+++
by = "dt-office"
at = 2026-12-30T23:15:35Z
+++

Automatic review of DT-SECRETS-TASK-0554 (72cef48, b0f1cb5, c31eb30) by the lead dt-office, with code-reviewer and project-security-review, and document-reviewer, each in a fresh agent. The code has no MAJOR finding: the client compares builds through `dt_build_identity::Handshake`, counts `ERR` to `BUILD` as an older daemon, `BUILD` is a bare verb under the existing line limit and deadlines, the peer check is unchanged, and DES-0033 states protocol 1, the reply, the older daemon's reply, byte-exact examples and the sequence diagram. `cargo test --offline --all-features` passed 340 tests on the six crates, `shellcheck` and `tools/test_clipboard_sync_install.py` passed, `docs-librarian validate`, `check-tables` and `check-links` passed. The documents state two facts that are false.

MAJOR ARCH-0026:613-622 (lifetime section), :67-71 (0.11 revision entry), :952-955, and ARCH-0011:1318 (THR-MP-66): they state without a condition that the package `dt-clipboard-sync` restarts the daemon and warns about a stale copy. `packaging/debian/` has no postinst, so only the Arch package does that, and ARCH-0026:989 states the opposite of the lifetime section. The threat model counts on a restart that a Debian install does not make.
Remedy: add `packaging/debian/dt-clipboard-sync.postinst` for `configure` that runs the same steps as `packaging/arch/dt-clipboard-sync.install`, from one script both packages install, with its test; or state "the Arch package" in each of the four places and record the Debian residual in THR-MP-66. Remove the "Implementation status" row of ARCH-0026:966-989 (CC-5), since the lifetime section then states the design.

MAJOR MAN-0023:230-236: the manual states that for a daemon of another release or build the mpass-tui status line shows a warning with both releases. `copy_with` (client-lib/mpass-client/src/clipboard.rs:595-622) appends the warning to the copy report, which is then about 300 characters, and `tui/mpass-tui/src/screen.rs:927-929` puts that report in one `Piece::message(...).priority(1)` of a one-row `StatusBar`; `dt-tui-widgets` `statusbar.rs` `place` (347-368) drops the lowest-priority item whole when it does not fit. So on an 80-column terminal the person sees neither "copied", nor the warning, nor the refusal "not copied". This was found by reading the code; check it with a test of the drawn row at 80 columns. If the row shows the text, state that in the reply and drop this finding.
Remedy: show a short warning in the status line and the full text where it fits (a dialog or a line of its own), with a test of the drawn row at 80 columns; or correct MAN-0023 to what the person sees. This can be made together with the rework of DT-SECRETS-TASK-0036.

Fix in the same change:
- MINOR DES-0033:1090: the table of `PAUSE` outcomes lacks the new error `OtherRelease` (871-877), which `secret.rs` `take_pause` refuses through its catch-all; add it to the refused row.
- MINOR ARCH-0011:1318 and ARCH-0026:949-952: "nothing is copied" for a daemon of another protocol holds only without `--unpaused` (mpass) or `unpaused=#true` (treemenu), which copy through `Unpaused::Allow`; add that condition and name the residual.
- MINOR MAN-0017:759-761: the command also stops for an older daemon that replies `ERR unknown command` to `BUILD`; state that.

The other MINOR and NIT findings go to a follow-up handoff after the approval.

Reviewed up to: c31eb30ebdd987459a8f1db5bbc984cfb6e51d88
