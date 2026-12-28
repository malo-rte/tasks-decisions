+++
by = "dt-office"
at = 2026-12-28T00:23:58Z
+++

The lead's automatic review of commit 91fa962a found one MAJOR finding and one NIT finding.

R-001 MAJOR. The test `run::tests::a_dialogs_settings_file_is_checked_as_one_view` (`cli/keymap-check/src/run.rs:320-345`) fails at HEAD, so the full test run of dt-shared's release fails.
- Its fixture declares `view "yes-no-question"` without `modal` and binds only `y`, `n` and `?`, and it expects only the REQ-KEY-034 finding and the missing Esc of REQ-KEY-039.
- The rules of 91fa962a in `lib/input/keyhydra/src/keymap-check.default.kdl:81-87` now also report Alt+a missing (REQ-KEY-038), Alt+x missing (REQ-KEY-039), and `y` and `n` refused outside a modal; 8f275aef already added the REQ-KEY-273 finding, so the test has failed since that commit.
- The commit message reports `cargo test` for keyhydra and dt-wl-dialog only, not for `keymap-check`, which reads the changed rule table.
- Evidence: `cargo test --offline --no-fail-fast -p keyhydra -p keymap-check -p dt-tui-widgets` gave keymap-check 13 passed and 1 failed.
- Action: update the fixture and the expected lines, for example declare `view "yes-no-question" "modal"` with `M-a`, `M-x`, `y` and `n`, so that only the REQ-KEY-034 and Esc findings remain. Run `cargo test -p keymap-check` with every change to `keymap-check.default.kdl`, and state every crate that reads a changed file in the commit message.

R-002 NIT. `gui-components/dt-wl-dialog/src/wayland.rs:632`: no test reaches the call of `keys::typed_text` in `App`, because the test helper `press_char` (`state/tests.rs:366`) applies `typed_text` itself. Call one shared function from both, or link the two calls with a comment.

Checked and found right: the keyhydra test `a_question_answers_on_alt_a_and_alt_x_and_on_y_and_n_only_in_a_modal` covers a modal, a question on the screen and `y`/`n` alone; Confirm, dt-wl-dialog and the check bind the same keys; the changelog states that a dialog file with only `y`, `n` and Esc now fails the check. Not run: the dt-wl-dialog tests (xkbcommon.pc is missing in the reviewer's environment), clippy and run-static-checks.sh.

Reviewed up to: 91fa962ab61eec38316781a46acf4922301a67cb
