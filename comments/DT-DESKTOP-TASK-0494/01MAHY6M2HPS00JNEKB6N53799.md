+++
by = "dt-office"
at = 2026-12-23T17:11:53Z
+++

Automatic review of DT-DESKTOP-TASK-0494, commit 5bd939a1, by a fresh code-reviewer agent. Disposition: send back, two MINOR findings. Points 1 to 5 and 7 of the earlier findings are corrected; point 6 moves keymap::keys() before TerminalGuard::enter (main.rs:332-333).

- MINOR tui/wfm/tests/help.rs:98-113: dump_with_keymap creates $TMPDIR/wfm-help-keymap-PID-N/wfm/keymap.kdl and never removes it, so each run leaves two folders (test-writing-rules TST-9); dump_into in dump_pipe.rs removes its folder. Remove the folder after the run, or return a tempfile::TempDir from the helper.
- MINOR tui/wfm/src/main.rs:328-333: no test covers the point 6 fix, that the keymap warning is printed before the alternate screen opens (TST-18). A later change could move keymap::keys() back into run without a failing test. Add a component test that runs wfm with no terminal and a user keymap.kdl that is not KDL, and asserts that the loader's warning reaches standard error before the error of TerminalGuard::enter, with XDG_RUNTIME_DIR, XDG_STATE_HOME and the configuration folders on scratch folders. Otherwise record the manual check and why a test is not practical, in the task and in a comment beside the code.

Ran: check_commit_message.py (passed), prose-lint on the changelog fragment (exit 0). Not run: cargo and the tests (the git dependencies are not fetched).

Reviewed up to: 9f95dc94196bdbdbc19f1179e6e738fcdd90e1e8
