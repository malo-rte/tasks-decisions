+++
by = "dt-office"
at = 2026-12-30T22:19:58Z
+++

Automatic review of DT-SECRETS-TASK-0036 (0aa119a, a54db9c) by the lead dt-office, with code-reviewer and project-security-review in a fresh agent. mpass-tui uses the shared components of dt-shared v0.42.0 with no local widget, its keys come from `src/keymap.default.kdl` through keyhydra, the copy goes through `mpass_client::clipboard::copy` in `Zeroizing` buffers with the clipboard-sync pause, `mpass_core::Secret` is wiped on drop, and the layout follows PL-4, PL-6 and PL-13. `cargo test --offline` passed for mpass-tui (61), mpass-client (47), mpass-core (149) and mpass-cli. The lead's accepted lines (typed entries in DT-SECRETS-TASK-0652, the touch request in the status line) hold.

MAJOR `docs/architecture/DEV-TOOLS-ARCH-0011-trust-model/DEV-TOOLS-ARCH-0011-trust-model.adoc`: the lead accepted that the drawing buffers of ratatui are not wiped only as a residual risk that the threat model records, and ARCH-0011 does not mention `mpass-tui` at all. THR-MP-57 to THR-MP-61 (summary at line 1232) list only `mpass` as the program that copies a field and is started again as its holder, and "Residual risks and assumptions" (line 1313) leaves the program out. A shown password stays in the cells of ratatui's two `Buffer`s and in the program's own `String`s (`tui/mpass-tui/src/opened.rs:186-216`, `screen.rs:497-506` into the shared `Prompt`'s `LineEdit`) after its screen closes. The manual (`DEV-TOOLS-MAN-0023-mpass-tui.adoc:32`) states that it "is dropped from memory when you close it", which holds only for `mpass_core::Secret` (`project-security-review`: an accepted residual risk needs a documented decision).
Remedy: add a THR-MP row for `mpass-tui` that states which copies keep a shown field until the memory is reused, the compensating controls (`dt_secure::disable_dumpable` at start, the alternate screen only, every field hidden until the person shows it) and the owner of the decision; extend THR-MP-57 to THR-MP-59 to `mpass-tui` as a second holder (`main.rs` calls `hold_if_asked`); correct the manual at line 32.

Fix in the same change:
- MINOR `tui/mpass-tui/src/opened.rs:186-216`: build the program's own copies of a shown field (`first_line`, `shown`, the `format!` of a note, `cells`, the aligned strings of `columns::align`) in `Zeroizing<String>` and wipe them after `draw_with`, so that the THR row lists only the copies the program cannot wipe.
- MINOR `tui/mpass-tui/src/terminal.rs:103-110` with `:151`: a panic on the job thread runs the panic hook of `termguard`, which leaves raw mode and the alternate screen, and the loop then keeps drawing on the main screen in cooked mode; a shown field is written to the scrollback, against the acceptance. Treat `Disconnected` as fatal so that the guard drops and the program exits 1, and test it with a stand-in daemon that panics in `decrypt`.
- MINOR `tools/install/programs.sh:19-20` and `:37`, `install.sh:12`, `uninstall.sh:10`: `./install.sh` does not install `mpass-tui`. Add `tui` to both loops and the comments, add `tui/mpass-tui/install.sh` on the pattern of `cli/mpass/install.sh`, and add a check to the full test run that every `[[bin]]` under `cli/`, `daemon/`, `gui/` and `tui/` has an installer that `installers()` lists.

The other MINOR and NIT findings go to a follow-up handoff after the approval.

Reviewed up to: a54db9ca0555870b25af15a9666335579c3a5645
