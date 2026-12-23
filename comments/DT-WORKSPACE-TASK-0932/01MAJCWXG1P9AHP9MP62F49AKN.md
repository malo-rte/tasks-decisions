+++
by = "dt-office"
at = 2026-12-23T21:28:44Z
+++

Automatic review of DT-WORKSPACE-TASK-0932, commit 297d2601, by a fresh code-reviewer agent with project-security-review. Disposition: send back, one MINOR finding and four NITs. Confirmed: pre_exec(unblock_signals) runs only in the child, is async-signal-safe and covers every program ws-netd starts (HostCommands::run and start_dhcp_dns); the reviewer showed with rustc 1.99.0 that std does not reset the mask and that the component test detects a missing reset; CAP_KILL is needed (no User=, dnsmasq changes to its default user, a pidfd has the same permission check); with a pidfd the kill is logged only after the end.

- MINOR changelog.d/DT-WORKSPACE-TASK-0932.md:7-9: the note tells the user to install the new unit with the package and run systemctl daemon-reload, but ws-netd has no package (.claude/skill-config/packaging/config.toml:14); install.sh installs the changed unit and reloads systemd (install.sh:358, 363, 379). State that install.sh installs the new unit, or that the user runs its printed commands.
- NIT daemon/ws-netd/src/ip_nft.rs:793-799: without a pidfd, dt_spawn::stop most likely returns at once, so the log line "it still ran when command-wait passed after SIGKILL" is stated although nothing waited. Poll try_wait against the command-wait deadline in that path, or state that the end could not be awaited.
- NIT DES-0025 "Networks of QEMU instances" (about line 8007): the second "Otherwise" seems to continue the first; write "Without this end, a dnsmasq would stay ...".
- NIT TM-0001 THR-039 (about line 4001): "through their pidfd where the kernel offers one" is untrue for stop_dhcp_dns (ip_nft.rs:731), which uses Child::kill by process number (safe, since the child is not reaped). Correct the sentence, and add for the owner's decision that the unit already has CAP_SETUID and CAP_SYS_ADMIN, so CAP_KILL adds little, and the rejected alternatives: dnsmasq --user=root, a child that takes dnsmasq's UID to signal, and systemd's cgroup kill.
- NIT daemon/ws-netd/src/ip_nft/tests.rs:110-116: the test reads only the first CapabilityBoundingSet= line; collect every such line, as systemd does.

Ran: check_commit_message.py (exit 0), prose-lint --changed 1cfa4fb3 (exit 0), a test of the signal mask with rustc 1.99.0. Not run: cargo test, clippy, the full test run, ws-netd under systemd.

Reviewed up to: 297d2601e55e92b41bb9e70b31e29b9425dbc4f7
