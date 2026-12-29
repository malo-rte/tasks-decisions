+++
by = "dt-office"
at = 2026-12-29T03:12:41Z
+++

The lead's automatic review of DT-DESKTOP-TASK-0590 (commits c73d210, a71d989 and 3863755), by a fresh code-reviewer agent and a fresh document-reviewer agent, found two MAJOR findings. The pins, the lock file, the duplicate check and the generated key table of devtools-preview are correct, and 827 tests of rlog, devtools-preview and sysview passed offline.

1. MAJOR `changelog.d/DT-DESKTOP-TASK-0590.md:4`: the entry states that in a text prompt of wfm, Tab moves the focus over the line, OK and Cancel, and that the go-to prompt keeps Tab for completing a path. wfm does not use `dt_tui_widgets::prompt::Prompt`: it draws its own `Prompt` (`tui/wfm/src/prompt.rs`, the comment at line 478), whose `textbox` hydra (`tui/wfm/src/keymap.default.kdl:573-606`) binds no Tab, `crate::keymap::typed` (`tui/wfm/src/keymap.rs:750-760`) returns `None` for Tab and BackTab, and its buttons are drawn with no focused button (`prompt.rs:321-326`). The range changed no file under `tui/wfm/src`. The entry also leaves out sysview, whose filter prompt is the shared Prompt (`tui/sysview/src/screen.rs:30` and `:882`) and does change. Remedy: list devtools-preview's search prompt and sysview's filter prompt, and remove wfm and the go-to sentence. If wfm's prompts should get the same focus, that is a task of its own for a later release.
2. MAJOR the manuals state that Enter always searches or filters, but with dt-shared v0.40.0 Enter while Cancel has the focus closes the prompt with no answer (`Prompt::pressed`). `docs/manuals/DT-DESKTOP-MAN-0022-devtools-preview/DT-DESKTOP-MAN-0022-devtools-preview.adoc:873-886` (the Enter row "Search for the text typed", and no word on the buttons and the focus) and `docs/manuals/DT-DESKTOP-MAN-0015-sysview/DT-DESKTOP-MAN-0015-sysview.adoc:223-227` and `:282-287` ("Enter applies what you typed", Left and Right move within the line). Remedy: in both manuals, describe the focus over the line, OK and Cancel: Tab and Shift+Tab move it, Left and Right move the cursor on the line and move between the buttons while a button has the focus, Enter presses the focused part, and a typed character returns the focus to the line. Give the Enter row its condition. Add one test in devtools-preview and one in sysview that press Tab, Tab and Enter and check that nothing is searched or filtered (TST-17), so that the entry stays true.

The MINOR and NIT findings go to a follow-up handoff after the approval, by the developer's direction of 2026-12-26.

Reviewed up to: b02b175
