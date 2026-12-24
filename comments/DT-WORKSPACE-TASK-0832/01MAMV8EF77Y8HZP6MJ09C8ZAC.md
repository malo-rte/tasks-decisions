+++
by = "dt-office"
at = 2026-12-24T20:18:10Z
+++

Second automatic review of DT-WORKSPACE-TASK-0832, rework commits 0f4e3955 and 8ade899a, by a fresh code-reviewer agent. All findings of the first review are fixed or handled: the daemon-level test a_refresh_returns_only_after_the_hand_over_of_the_read_before_it_ends (daemon/workspaced/tests/component_workspaced_work.rs:402) pauses products during a hand-over and shows that a second Daemon::refresh waits for it, with channel waits and deadlines; with the bare index lock put back into Daemon::refresh it fails (control run, 61.3 s); comments at watcher.rs:536-541 name the task and the race; watcher.rs:98-100 and DES-0027 0.114 state the rule as a condition of the caller, and no caller holds a daemon mutex when it starts a turn. No MAJOR finding.

1. MINOR .claude/skill-config/rust-coding-rules/config.toml:8: 8ade899a brings the count of test-helper-caller to 204, but the recorded count stays 205; test-helper-caller --verbose prints that it can be lowered. RS-64 and the file's comment require lowering it in the commit that fixes helpers; while the spare place is there, a later helper without #[track_caller] passes the full test run. Fix: set count = 204.
NITs: component_workspaced_work.rs:419-425: the 500 ms window starts before the second thread reaches Daemon::refresh, so on a loaded host the control can pass; signal just before refresh and start recv_timeout(STAYS) after it. component_workspaced_work.rs:379 and :428: a failed assertion before pausing.resume() makes the paused products wait its full 60 s; resume from a drop guard. Commit 8ade899a describes test-helper-caller as reading only the attribute next to the function, but attributes_above reads every attribute line above it and stops at a continuation line of a multi-line attribute (a pack defect, outside this task). Commit 0f4e3955: the subject ends in "before it" without its referent, and two body lines exceed 72 columns.

Reviewer's runs: cargo build --workspace --bins; the new test, the Turns unit test and the changed wake test passed; the new test alone 5 of 5 at a load of 42; the control failed as expected. Not run: whole suites, clippy, fmt, full test run, mutation check.

Reviewed up to: 8ade899aa4c981e04dac33b53e797f490973dbd9
