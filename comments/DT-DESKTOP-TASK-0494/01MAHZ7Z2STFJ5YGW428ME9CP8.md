+++
by = "dt-office"
at = 2026-12-23T17:30:05Z
+++

Second automatic review of DT-DESKTOP-TASK-0494, commits 092e355 and 36ccfcf, by a fresh code-reviewer agent. Disposition: send back, one MINOR finding. The first earlier finding is fixed: dump_with_keymap owns a Scratch value whose Drop removes the folder. The second is fixed in part: the_keymap_warning_comes_before_the_screen_opens points XDG_RUNTIME_DIR, XDG_STATE_HOME, XDG_CONFIG_HOME, HOME, WFM_STATE_FILE, WFM_LOG_FILE and WFM_EXECD_SOCK at the scratch folder, sets WFM_NO_DAEMON_AUTOSPAWN=1, and would fail with the old order where no controlling terminal exists.

- MINOR tui/wfm/tests/help.rs:145-180: the test hangs when the process that runs it has a controlling terminal. It relies on stdin(Stdio::null()) for "no terminal" (comment at 147-149), but crossterm's enable_raw_mode (main.rs:1001) opens /dev/tty when standard input is not a terminal, and env_clear() does not remove the controlling terminal. Under cargo nextest in a terminal or a full test run on a pseudo-terminal, wfm puts that terminal in raw mode and waits for keys, and output() at line 170 waits until q or a timeout; a stopped wfm leaves the terminal raw (TST-8, TST-9). Start the child without a controlling terminal (setsid in pre_exec, or the setsid program that run-all-tests.sh:1989 expects), or run wfm on a pseudo-terminal with dt_tui_terminal::played_terminal and assert that the warning comes before ESC[?1049h; correct the comment. Verify with cargo nextest run -p wfm --test help in an interactive terminal. (Inferred from crossterm 0.29's tty_fd, not run.)
- NIT help.rs:158-159: "Nothing of the machine the test runs on is read or written" is not true; keymap::keys() reads the site layer /etc/wfm/keymap.kdl (keymap.rs:774-786).
- NIT help.rs:122-126: Scratch::drop discards a failed remove_dir_all with let _ =; panic on the error when !std::thread::panicking() (TST-9), as dump_into in dump_pipe.rs:30 does.

Ran: check_commit_message.py (passed), prose-lint on the two test files (exit 0). Not run: cargo and the tests (the git dependencies are not fetched).

Reviewed up to: 36ccfcf76622f7e7e9fb284b936dce9b8914e857
