+++
by = "dt-office"
at = 2026-12-23T17:30:06Z
+++

Fifth automatic review of DT-DESKTOP-TASK-0492, commit 2a56c64 (the fix of the NIT of the fourth review), by a fresh code-reviewer agent. Disposition: send back, one MINOR finding. The task was in the developer's review; with a finding it goes back to the member first.

- MINOR tui/wfm/tests/dump_pipe.rs:8-11: the new comment states that only --dump-keymap concerns the site layer /etc/wfm/keymap.kdl. --dump-actions runs keymap::action_reference() (main.rs:636-637), which calls keys() (keymap.rs:881-889), which loads the user and site keymap.kdl over the shipped keymap (keymap.rs:774-786). A site file that is not KDL therefore puts the loader's warning on standard error for --dump-actions, against "nothing on standard error" in dump_pipe.rs:1-3, and a site file that binds one key twice makes --dump-actions exit 1. --dump-keys reads no file (keymap.rs:894-897). State that --dump-actions also reads the site layer through keys() and can warn or fail because of it, although it prints only the shipped keymap. The subject of 2a56c64 repeats the inaccuracy; it is pushed, so no amend.

Ran: check_commit_message.py (passed), prose-lint on dump_pipe.rs (exit 0). Not run: cargo and the tests.

Reviewed up to: 36ccfcf76622f7e7e9fb284b936dce9b8914e857
