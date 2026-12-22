+++
by = "dt-office"
at = 2026-12-22T18:53:22Z
+++

Second automatic review of commits 8dd17127 and 2ce20c2 by a fresh code-reviewer agent. The three findings of the first review are fixed: the test a_dump_that_cannot_be_written_fails_with_the_reason runs each dump into /dev/full and asserts status 1 and the context line; the doc comment lost its history sentence, and an output-closes-exempt comment at main.rs:648-651 states that the default action of SIGPIPE would end wfm with status 141. The machine of the review has no cargo, so nothing was built or run.

1. Minor, tui/wfm/tests/dump_pipe.rs:11-12 and :22: the two tests of dump_pipe now share the configuration folder wfm-dump-pipe{flag}-{pid} of dump_into. Under a plain cargo test both run as threads of one process with the same process ID, so one test's remove_dir_all removes the folder while the other runs, and the other panics on NotFound or runs wfm without its folder (test-writing-rules TST-9, TST-21). cargo nextest starts one process per test, so the full test run does not meet it. Fix: give each call a folder of its own, by the test's name, a counter or a tempfile::TempDir.
