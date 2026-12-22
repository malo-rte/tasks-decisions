+++
by = "dt-office"
at = 2026-12-22T15:45:50Z
+++

Automatic review of commit 8dd1712 by a fresh code-reviewer agent. The fix covers the three dumps to standard output and reports every other write error with status 1. The machine of the review has no cargo, so the agent built nothing and ran no test; it judged the test by reading it.

1. Minor, tui/wfm/tests/dump_pipe.rs:30-41 with tui/wfm/src/main.rs:648-655: no test checks that a write error other than a broken pipe still fails the dump. If a later change widens the match arm to Err(_) => Ok(()), then wfm --dump-keymap > /dev/full exits 0 and prints nothing, and the test still passes (test-writing-rules TST-17, TST-38; cli-tool CLI-15). Fix: add a case that runs each dump with standard output opened on /dev/full and asserts exit status 1 and the line "error: write the dump to standard output" on standard error.

2. Nit, tui/wfm/src/main.rs:645-647: the reason why wfm does not call dt_cli::end_when_output_closes is only in the commit message, and the doc comment's last sentence about print! is history (code-comments). The output-closes check of cli-tool asks every program to call that function, so a maintainer may add the call and lose exit status 0. Fix: replace the history sentence with an output-closes-exempt comment that states the reason.

3. Nit, the message of 8dd1712: the deciding reason is that SIGPIPE with SIG_DFL ends the process by the signal, which the shell reports as status 141, while the acceptance requires status 0. The dumps return before wfm starts a thread, and wfm writes to no pipe of a program it starts, so the two stated reasons do not decide it. Fix: state the deciding reason in the comment of finding 2; no amend of the pushed commit.
