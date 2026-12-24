+++
by = "dt-office"
at = 2026-12-24T03:04:59Z
+++

Automatic review of DT-WORKSPACE-TASK-0932 by the lead dt-office, on b6940c93 (code-reviewer). Reviewed up to: b6940c9368f06a0c568264e366abdb52f7a77ee6

The fix of the flaky read is correct: the fake reads /proc/$$/status in the shell itself, with no fork in flight, and with SIGTERM and SIGINT blocked it reports SigBlk 0000000000004002, so the test still fails without the fix of 0932.

MINOR, daemon/ws-netd/tests/component_ws_netd_ip_layer.rs:344-353: the test a_dnsmasq_of_ws_netd_starts_with_no_blocked_or_ignored_signal passes only when /bin/sh is dash. Under bash 5.2.37, with an empty mask and default dispositions, the fake reports SigIgn 0000000000000004, because bash ignores SIGQUIT itself, so the assertion at line 412 fails on a host whose /bin/sh is bash, such as the developer's Arch host where the host tests of ws-netd run. The fake reads the shell's own dispositions, not only the ones ws-netd set (code-comments: an unstated assumption; TST-36: the fake is more permissive than the real program). The old sed fake failed there too. Remedy: use #!/bin/dash and state the assumption in the comment at lines 339-342, or make the fake a small test program that reads /proc/self/status before it changes anything.

NIT, line 351: set -- $blocked $ignored splits words on purpose; mark it with a comment or strip the tab with ${line#SigBlk:?} and quote the expansions (SH-10, ShellCheck SC2086).
