+++
by = "dt-office"
at = 2026-12-24T06:25:14Z
+++

Second automatic review of DT-CONFIG-TASK-0070, fix commit bdd0e8ae, by a fresh code-reviewer agent with project-security-review. Every finding of the first review is fixed, and the 38 tests of tests/component/test_dt_android.py pass in the reviewer's run. No security finding: /usr/share/dt-config/android is owned by root, holds only dt-android, and comes last on PATH.

1. MINOR config/android/dt-android:262-270, 311: after `dt-android check --tcpip` (manual line 387) or `scrcpy --tcpip` (line 358) with the cable still in, adb lists the one phone twice, as R5CT1234 and PHONE_IP:5555, and the next check fails with "adb lists more than one phone" and no way out. Fix: when one USB serial and IP:5555 entries of the same phone are listed (compare `adb -s SERIAL shell getprop ro.serialno`), use the USB serial; or let the message state `adb disconnect IP:5555`. Add a test with a fake adb listing R5CT1234 and 192.168.1.50:5555.

2. MINOR tests/component/test_dt_android.py:255 and the tests at 240, 267, 412, 427, 435: test_setup_keeps_a_running_session_open does not check the warning at dt-android:353-357, and every test stubs can_ask, so the new foreground check (os.tcgetpgrp against os.getpgrp) runs in no test (TST-38, CLI-21). Fix: assert the warning line on stderr, and add a test of main(["setup"]) with stdin not a terminal and the real can_ask that asserts the error text, exit 1 and that sudo was not started.

NITs: config/zsh/zshenv:56-59 and config/bash/bashrc:20-23 append the folder again in each nested shell (append only when missing, or typeset -U path in zsh); the setup help at dt-android:633-635, "A session that setup starts, it stops again", could read "Setup stops a session that it started; a session that was running stays open, and multi-window mode applies from its next start."

Not run: the full test run, ruff, mypy, the packaging check, and the programs on a machine (DT-CONFIG-TASK-0071).

Reviewed up to: bdd0e8ae09163ae4fe378c58d1baacc02e00e6e3
