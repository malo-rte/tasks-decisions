+++
by = "dt-office"
at = 2026-12-24T05:27:17Z
+++

Second automatic review of DT-WORKSPACE-TASK-0935, fix commit 9ec30c27 (fc776291..9ec30c27), by a fresh code-reviewer agent with project-security-review. The MAJOR finding is fixed: wsidle's stop_on_signals (main.rs:142-157) installs the signal-hook handler, then clears the mask, before any thread starts, so no git start of wsidle, its own or through taskctl-core, runs with a blocked signal; no other SIG_BLOCK, sigwait or SIG_IGN remains in wsidle, taskctl-core or workspace-core. The new test no_thread_of_wsidle_blocks_a_signal_and_sigterm_stops_it checks SigBlk of every thread. Both MINORs and both NITs of the first review are fixed, and workspaced now sets the handler before it clears the mask. No new security finding.

1. MINOR. daemon/wsidle/src/run.rs:209-211 and daemon/wsidle/tests/component_wsidle_run.rs:420-422: two comments still state that "the scheduler blocks SIGTERM and SIGINT in every thread, for the thread that waits for them", which 9ec30c27 made untrue. A maintainer may remove the child reset as dead code. Reword both to the reason DES-0030 gives: the runner clears the mask so that a caller which blocks signals passes no mask on (code-comments).

NITs:
- daemon/wsidle/tests/component_wsidle_signals.rs:47-67: wait_until also succeeds when wsidle exits early; put the log in the masks.len() > 1 assertion, or check try_wait first (TST-28).
- daemon/ws-netd/src/bridges.rs:60-61: the doc of Bridges::tap describes the error only as the sentence of the failed change; it now also holds the sentences of each dnsmasq that the undo killed.
- MAN-0014 line 13686: the exit-1 row of wsidle does not name the new start failure "wsidle cannot make its stop" (main.rs:149).

Not run: the build and the tests.

Reviewed up to: 9ec30c274ba98e2cb3cddccd9c4dd21937e1ce8b
