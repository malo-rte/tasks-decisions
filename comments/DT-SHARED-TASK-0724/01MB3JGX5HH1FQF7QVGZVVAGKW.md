+++
by = "dt-office"
at = 2026-12-30T13:34:07Z
+++

The second automatic review of DT-SHARED-TASK-0724 (fix 4696472, code-reviewer in a fresh agent) found every finding of the first send-back fixed: Alt with its text is one press, Copy, Cut, Paste and PasteImage read as C-c, C-x and C-v, a dead key is no press, the kittest cases of C-v and M-a fail at 8c1db7a, and `is_dark` uses the WCAG 2.2 contrast (keeping `#a0a0a0` light is right). An unbound C-v keeps the pasted text. One MAJOR finding is new.

- MAJOR `gui-components/dt-egui/src/keys.rs:26-28` and `:100-111`, and the changelog fragment: a bound `C-v` matches only while the clipboard contains something. egui-winit 0.38.1 reads the clipboard on Ctrl+V first and sends `Event::Paste` only when the text is not empty, or `PasteImage` for an image; otherwise it sends no event at all, not even a key event (`egui-winit-0.38.1/src/lib.rs:1148-1165`). An egui program that binds `C-v` to `select-block`, as `detail.default.kdl:38`, `hex.default.kdl:35` and `preview.default.kdl:44` do, does nothing on Ctrl+V with an empty clipboard. And with a secret that dt-wayland's holder serves once on the clipboard, a bound Ctrl+V makes egui-winit receive the secret: the adapter drops the text, the holder counts it as the one paste and withdraws the copy, and the person's real paste later receives nothing (reasoned from the code, not reproduced). The module comment states that Ctrl+V arrives as `Paste` and reads as C-v, which is untrue for an empty clipboard.
  Remedy: turn off egui-winit's clipboard shortcuts (`State::set_clipboard_shortcuts(false)`, `lib.rs:293`), so that Ctrl+C, Ctrl+X and Ctrl+V arrive as key events and the adapter returns an unbound C-v to egui as a paste request; add a test with an empty clipboard. If eframe 0.38 does not let a program reach that setting, state the limit in the module comment, the changelog and DT-SHARED-ADR-0141, and tell the lead, who decides whether to accept it.

Fix in the same change:
- NIT `gui-components/dt-egui/Cargo.toml:21`: the comment states "the relative luminance of WCAG 2.2", where the crate uses the contrast ratio.

After this second send-back, the developer reviews DT-SHARED-TASK-0724.

Reviewed up to: 46964721296714984143eef10ad3d38a9908fbb1
