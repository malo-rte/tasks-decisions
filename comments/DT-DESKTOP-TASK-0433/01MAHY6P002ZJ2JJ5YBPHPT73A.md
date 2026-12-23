+++
by = "dt-office"
at = 2026-12-23T17:11:55Z
+++

Automatic review of DT-DESKTOP-TASK-0433, commit 6f258aa2, by a fresh document-reviewer agent with user-manual and doc-code-sync. Disposition: send back, two MINOR findings. The exit-2 command lines, the fault search messages, the keys without a shipped binding, F1, the --keymap refusal, the broken keymap and config.kdl messages, the print theme, the status-bar report and the wheel step match the code.

- MINOR DT-DESKTOP-MAN-0022-devtools-preview.adoc:304-305: "The prompt keeps at most 256 characters and drops each control character" is not what the code does: the prompt (LineEdit) keeps all pasted text, and Pager::search drops control characters and uses the first NEEDLE_MAX = 256 (screen/pager.rs:86, 447-452). Write "A search uses the first 256 characters of the text, and leaves out each control character."
- MINOR lines 476-484 ("Changing the colours"): the section names the theme and status-bar nodes but has no key, valid value, example, expected result or reference; DT-SHARED-MAN-0005 is missing from "Related documents" (line 49); a tui.kdl layer that is not KDL is also reported on the bottom line (suite.rs:65); the user path is $DT_CONFIG_DIR or $XDG_CONFIG_HOME/dt/tui.kdl. Add an example and the result to check, refer to DT-SHARED-MAN-0005 by its ID and add it to the related documents, state the user path as the other paths are stated, and state that a broken tui.kdl is reported on the bottom line.
- NIT line 443: add "when it is an absolute path" for DEVTOOLS_PREVIEW_CONFIG_DIR, as line 682 states.
- NIT lines 471-474: the message for a keymap that is not KDL goes to standard error before the screen opens; state "on standard error" as line 688 does.
- NIT line 669: the exit-1 row does not list that the suite's terminal settings could not be read (screen.rs:323-324).
- NIT lines 337, 392, 713: <<_moving>> and <<_changing_the_keys>> point to generated IDs, and validate_asciidoc.py fails on them (already on next before this commit); give the two sections explicit anchors.
- NIT: the manual has no revision history of its own.

Ran: prose-lint (0 to fix, no warning on changed lines), validate_asciidoc.py --syntax-only (3 errors, all older than the commit), check_changelog.py and check_commit_message.py (passed). Not run: devtools-preview itself.

Reviewed up to: 9f95dc94196bdbdbc19f1179e6e738fcdd90e1e8
