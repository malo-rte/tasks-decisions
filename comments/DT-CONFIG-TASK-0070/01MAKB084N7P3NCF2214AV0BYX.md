+++
by = "dt-office"
at = 2026-12-24T06:14:50Z
+++

Automatic review of DT-CONFIG-TASK-0070, commit 3994be14, by a fresh code-reviewer agent with project-security-review. No security finding: the only privileged command is sudo waydroid init, which the person starts; every subprocess gets an argument list. The 30 tests of tests/component/test_dt_android.py pass in the reviewer's run.

1. MAJOR config/android/dt-android:237-253: check_phone accepts every adb device in state device except emulator-*, and check_mirror starts scrcpy with no --serial. Waydroid's adb device is listed as IP:5555, which the manual (line 451) tells the person to connect. With no phone attached, the phone step passes and scrcpy mirrors Waydroid while the check prints that it mirrored the phone; with the phone attached as well, scrcpy refuses more than one device and the mirror step fails. DT-CONFIG-TASK-0071 cannot trust the result. Fix: pass the serial that check_phone found to scrcpy (--serial, or --select-usb), leave out the Waydroid address that waydroid status prints, and add component tests with a fake adb listing an IP:5555 device, with and without a phone, asserting the step results and scrcpy's arguments.

2. MINOR tests/component/test_dt_android.py:267-282: test_check_prints_only_the_failed_step and test_verbose_prints_the_passed_steps_too read the real /proc/filesystems and /var/lib/waydroid/waydroid.cfg; on the developer's laptop after setup every step passes and both tests fail (TST-42, TST-9). Fix: patch the two paths, as the script fixture does, or let the program read them from the environment that the tests set.

3. MINOR DT-CONFIG-MAN-0001 line 283: the manual writes every command as dt-android, but the package installs it only as /usr/share/dt-config/android/dt-android, which is not on PATH. Fix: the full path in the examples, or a link on PATH that the packaging check counts.

4. MINOR config/android/dt-android:309-316: setup runs waydroid session stop also when the person's session was running before setup, which ends the open apps without warning. Fix: stop only a session that setup started, or state it in the help and the manual.

5. MINOR tests/component/test_dt_android.py:237-240: test_setup_without_binder_exits_69 asserts only the exit code, not the KERNEL_OPTIONS text on stderr (TST-42).

NITs: setup runs sudo without checking that a person can answer (CLI-17; can_ask tests only isatty); the manual leaves out the step commands that check prints when a program is missing, and the reference of dt-android sits inside the Android Studio subsection.

Not run: the full test run, ruff, mypy, the packaging check, and Waydroid, adb or scrcpy on a machine.

Reviewed up to: 3994be14
