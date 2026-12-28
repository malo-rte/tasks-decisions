+++
by = "dt-office"
at = 2026-12-28T12:13:10Z
+++

MAJOR finding of the lead's automatic review of commit 8cf68b39 of DT-WORKSPACE-TASK-0987.

The palette opened over the shown keys runs a different action than the one chosen. The keymap binds `palette.open` in the prefix groups of `hydra "help"` (`tui/wsmux/src/wsmux-keys.default.kdl:1032` and `:1052`), which is active while the keys of a screen are shown (`Ctrl+] ?` or `F1`). `Server::palette_entries` (`tui/wsmux/src/server/palette.rs:54`) reads the entries from `self.keys.active_hydra()`, which is "help", so the palette lists "close the keys" (`Esc`) and "show the keys" (`?`). Opening the palette closes the shown keys (`Server::enter`, `tui/wsmux/src/server.rs:1779-1781`). On Enter, `palette_runs` (`palette.rs:136`) calls `take_modal_off` (`server/asks.rs:1385`), which enters the screen's own hydra and presses the stored keys there. `act` also runs `is_acted_on_before_the_screen` with the screen's hydra.

Failure scenario: on the Inbox with a reply typed, press F1, then `Ctrl+] a`, choose "close the keys" and press Enter. The palette presses Esc on the Inbox, which by the Esc rule of DES-0029 deletes the typed reply. On the Review or Plan tab the same Esc removes the marks; "show the keys" on the Plan tab types `?` into the search words. This breaks "Enter runs the action" of the acceptance and REQ-MUX-270.

Fix:
- Read the palette's entries from the same hydra that receives the pressed keys, for example by closing the shown keys before `palette_entries`, or remove `palette.open` from `hydra "help"`.
- Add a test that opens the palette from the shown keys on a screen with marks or a typed reply, runs an entry, and asserts that the marks or the reply are kept and that the entries equal those of the screen itself.

Smaller findings of the same review go to a follow-up handoff.

Reviewed up to: 8cf68b39d1c42e8b48c552e6293970502ef772ea
