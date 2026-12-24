+++
by = "dt-office"
at = 2026-12-24T04:06:23Z
+++

Automatic review of DT-WORKSPACE-TASK-0935, commit fc776291 (79bf05b2..fc776291), by a fresh code-reviewer agent with project-security-review. The changes to workspaced and ws-netd meet their part of the acceptance, and the new mask tests do not depend on the shell: their scripts print the same masks under dash and bash. The code after fork is async-signal safe, and the self-pipe of signal-hook is close-on-exec.

1. MAJOR. The task asks to check every daemon of dt-workspace for the same pattern, and the commit message and the audit note state that wsidle resets the mask in each child. That is untrue for git. daemon/wsidle/src/main.rs:131-169 (stop_on_signals) blocks SIGTERM and SIGINT before the scheduler starts, and fc776291 resets the mask only for the checks (run.rs:212) and the scheduled commands (schedule/actions.rs:287). wsidle's Git::run_allowing (repo.rs:91) and the git starts of taskctl-core that wsidle reaches (lib/taskctl-core/src/git/clone.rs:102, member.rs:175, bare.rs:18 and bare.rs:364, through file.rs:437 and repo.rs:145 and 202) start git with both signals blocked. Scenario: a git fetch or push of wsidle hangs on the network; at git-wait or at a systemd stop, git ignores SIGTERM and runs until SIGKILL, and the unit ends as failed, the fault this task removes from workspaced. Fix: make wsidle do what workspaced now does (clear the inherited mask, catch the signals with signal_hook::iterator::Signals), or route every git start of wsidle and taskctl-core through unblock_signals_of; add a component test that checks SigBlk of every thread of wsidle.

2. MINOR. MAN-0014 line 13344: the exit codes of workspaced still list "or SIGTERM and SIGINT could not be blocked" as a cause of exit 1. Since fc776291 the daemon exits 1 when it cannot unblock the signals it inherited or cannot catch SIGTERM and SIGINT (main.rs:66-80). Reword the row.

3. MINOR. daemon/ws-netd/src/bridges.rs:298-303: the new log line in undo for a killed dnsmasq after a failed request has no test; the_stop_of_one_network_reports_the_dnsmasq_that_it_killed covers only recheck_bridges, so dropping the loop in undo passes every test (TST-17, TST-38). Add a test where make_bridge fails after start_dhcp_dns, with the fake dnsmasq that ignores SIGTERM, and check the log line.

NITs:
- daemon/workspaced/Cargo.toml:47: the comment of libc states the daemon blocks signals; it uses libc for O_NOFOLLOW, O_CLOEXEC and the test's kill.
- daemon/workspaced/src/main.rs:66-80: unblock_signals() runs before Signals::new, so a pending SIGTERM inherited blocked is delivered with the default action and the daemon ends without its stop sequence. Install the handler first, then clear the mask.

Remark for 0932, not this task: the SigIgn check of a_dnsmasq_of_ws_netd_starts_with_no_blocked_or_ignored_signal still depends on the shell (bash adds SIGQUIT to SigIgn), as in 0932's findings.

Not run: the Rust tests, because the git dependencies of dt-shared were not in the cache; only the shell scripts of the mask tests ran, under dash and bash.

Reviewed up to: fc7762913495a1e0208ddf3ec278a04d78009add
