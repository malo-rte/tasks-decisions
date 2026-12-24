+++
by = "dt-office"
at = 2026-12-24T06:25:23Z
+++

Second automatic review of DT-CONFIG-TASK-0072, fix commit bdd0e8ae, by a fresh code-reviewer agent with project-security-review. Every finding of the first review is fixed: the check starts the AVD on a free console port, waits on and kills that serial only, keeps the Popen handle, and the step sdk prints the installed versions of platform-tools and emulator, which sdkmanager cannot pin. No security finding.

1. MINOR config/android/dt-android:540-549, 563-582: stop_emulator runs `adb -s SERIAL emu kill` without catching subprocess.SubprocessError or OSError. When adb hangs for COMMAND_TIMEOUT (30 s), TimeoutExpired leaves the finally block before the signal fallback, and Popen.__exit__ then waits with no timeout, so `dt-android check-emulator` never ends and the headless emulator keeps running (PY-24, PY-31). Fix: catch (OSError, subprocess.SubprocessError) around the emu kill and go on with wait(timeout) and kill(); add a test whose run raises TimeoutExpired for emu kill and assert that the fake emulator has ended.

2. MINOR tests/component/test_dt_android.py:495-501: test_an_emulator_that_ends_at_once_fails_the_boot asserts only ("boot", False), which the timeout also produces; without the emulator.poll() check in ready() (dt-android:576-577) the test still passes, and the message "ended with exit 3" is not checked (TST-38). Fix: assert that the detail contains "the emulator ended with exit 3", and that the fake clock stayed below the timeout.

Open question for DT-CONFIG-TASK-0073 at the machine: stop_emulator's emulator.kill() signals only the launcher that Popen started; if the launcher starts qemu as a child, qemu keeps running. The emulator runs in a session of its own, so os.killpg(emulator.pid, signal.SIGKILL) would end the whole group.

Not run: the full test run, ruff, mypy, the packaging check, and the emulator on a machine.

Reviewed up to: bdd0e8ae09163ae4fe378c58d1baacc02e00e6e3
