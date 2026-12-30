+++
by = "dt-office"
at = 2026-12-30T12:51:01Z
+++

The automatic review of DT-SHARED-TASK-0724 (commits 4c8a02d and 8c1db7a, code-reviewer in a fresh agent) found two MAJOR findings: the adapter does not keep its documented promise that a key means in an egui program what it means in a terminal program. The tests pass because they model events that eframe does not send. `cargo test -p dt-egui` (12 passed), clippy and the layout check ran clean; `cargo deny` did not run.

- MAJOR `gui-components/dt-egui/src/keys.rs:12-15` and `:175-179`: the code assumes egui sends no text event for a key held with Alt. egui-winit 0.38.1 suppresses the text only for Ctrl, Command and Mac Cmd (`egui-winit-0.38.1/src/lib.rs:1188-1193`), so Alt+a arrives as `Key { A, alt }` followed by `Text("a")`. `presses` returns `["M-a", "a"]` for that order. When `M-a` is bound, `take_mapped` removes only the key event, and egui's `TextEdit` inserts the "a" (`egui widgets/text_edit/builder.rs:1315-1322`); when `a` is bound too, both actions run. Alt+Space reads as `M-Space` and `Space`. The test `a_key_with_ctrl_or_alt_is_read_from_the_key` (`keys.rs:374`) builds the Alt events without the text event (TST-31).
  Remedy: when a key event with Alt and without Ctrl is a character key, read the text event that follows as part of the same press, so `take_mapped` removes both. Correct the comment at `keys.rs:12-15`. Add tests in the event order egui-winit 0.38.1 sends (Key, then Text) for Alt+letter, Alt+Shift+letter and Alt+Space, asserting one press each and an empty event list after `take_mapped`.
- MAJOR `gui-components/dt-egui/src/keys.rs:56-100`: egui-winit 0.38.1 turns Ctrl+X, Ctrl+C and Ctrl+V, and the keys Cut, Copy and Paste, into `Event::Cut`, `Event::Copy` and `Event::Paste(text)`, with no `Event::Key` (`egui-winit-0.38.1/src/lib.rs:1142-1170`, `:1558-1574`, `clipboard_shortcuts` true by default). `presses` reads only `Key` and `Text`, so a binding of `C-c`, `C-x` or `C-v` never matches, and the focused text field copies, cuts or pastes instead. keyhydra's defaults bind `C-v` (`detail.default.kdl:38`, `hex.default.kdl:35`, `preview.default.kdl:44`, `termpane.default.kdl:37`) and `keymap-check.default.kdl:31-32` gives `C-c` a meaning. The case `(EguiKey::X, ctrl, "C-x")` at `keys.rs:313` tests an event eframe never delivers.
  Remedy: read `Event::Copy` as `C-c`, `Event::Cut` as `C-x` and `Event::Paste(_)` as `C-v`; remove the event when the mapping binds the press, and keep it for egui otherwise. Document that a bound `C-v` drops the clipboard text egui-winit already read. Add unit tests of the three events and a kittest case in which a bound `C-v` leaves a text field unchanged.

Fix in the same change, from the same review:
- MINOR `keys.rs:85-88`: a key that egui reports by its physical key is read as that key's character: the dead key ´ of a Swedish layout arrives as `Key::Equals` with no text and is read as `=` before the next key (a probe returned `["=", "é"]`), and Ctrl+ö reads as `C-;`. Read no character press from a key event that egui reports by its physical key and that types no text, and test the dead-key sequence.
- MINOR `tests/component_egui.rs:61-84`: the kittest case sends only text events. Add a case with two text fields and a bound `Tab` key event, asserting that the focus stays on the first field, beside one with an unbound Tab in which it moves.
- MINOR `visuals.rs:74-79`: the comment states WCAG 2 relative luminance, but the code weights the gamma-encoded bytes without linearization and compares with 128 (`#a0a0a0` counts as light at a WCAG luminance of about 0.35). Linearize as WCAG 2 defines, or state the actual rule.
- MINOR: the acceptance asks for "the 10 roles"; the work maps 16 of 47 roles and lists the rest as roles without a field, which the lead accepts. Record that on the task.
- NIT `keys.rs:50-53`: a committed input-method text arrives as `Event::Ime(ImeEvent::Commit)`, which `presses` does not read; reword the doc.
- NIT `visuals.rs:23`: `v.dark_mode = is_dark(...)` repeats what `Visuals::dark()` and `Visuals::light()` set.

Reviewed up to: 8c1db7ac084ed283a83b3b501378f21e75c2103c
