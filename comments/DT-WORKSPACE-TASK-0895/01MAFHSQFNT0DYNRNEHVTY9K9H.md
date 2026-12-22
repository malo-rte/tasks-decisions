+++
by = "dt-office"
at = 2026-12-22T18:56:39Z
+++

Automatic review of commits bc09e176 and 6e368496 by a fresh code-reviewer agent. The adoption is complete: project.kdl and the 21 changed manifests pin dt-shared v0.35.0, Cargo.lock has each of the 30 dt-shared crates once at 488dc230, and the one change of v0.35.0 that dt-workspace uses, the keycaps of keyoverlay::Overlay, is adopted in wsmux and wsusb, with the hints still read from the keymap. The machine of the review has no cargo, so nothing was built or run.

1. Minor, tui/wsmux/src/config.rs (config.keycaps = suite.keycaps in Config::load, near line 402), tui/wsmux/src/server/picture.rs:189 and tui/wsusb/src/main.rs (.with_keycaps(suite.keycaps)): no test covers the lines that pass the suite's keycaps from tui.kdl and NO_COLOR to the drawing. The new tests build the Keycaps themselves, and the wsmux component tests use Config::from_text with the default keycaps. If one of the three lines is deleted, every test passes, yet ends "plain" and NO_COLOR=1 no longer change the keys drawn, against REQ-KEY-271 and REQ-KEY-272 of DT-OFFICE-REQ-0001, verified by a test of each tool (TST-38). Fix: one test for each tool that starts from a Suite, such as Suite::of over a keycaps { ends "plain" } document, or a component test that starts wsusb or the wsmux server with NO_COLOR=1 and asserts the bracket form.

2. Nit, tui/wsusb/tests/component_wsusb_screen.rs: the test writes the half circle as '\u{e0b6}', while the wsmux tests use dt_chars::NERD_FONT_PLE_LEFT_HALF_CIRCLE_THICK. Add dt-chars as a dev-dependency of wsusb and use the constant.

A remark that no commit of this task can fix: the subject of the pushed 6e368496 has 79 characters, over the limit of 72 (check_commit_message.py GC-05). Keep later subjects within 72 characters.
