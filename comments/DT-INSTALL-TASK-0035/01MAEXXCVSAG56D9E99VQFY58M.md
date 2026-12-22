+++
by = "dt-office"
at = 2026-12-22T13:09:07Z
+++

Second automatic review of DT-INSTALL-TASK-0035 (fix commit 732bd87), by a fresh code-reviewer. All six findings of the first review are fixed, shellcheck and the 21 component tests pass, and the new tests fail without the fixes they cover. No finding is MAJOR. These remain:

MINOR:
1. run-all-tests.sh:42-46, 126-127: the header documents 3 to 6 as statuses of test-report, but test-report check passes the command's own status through (run_report.py line 17, run_and_print 1727-1747). pytest that selects no test exits 5, which the header documents as a time-out; a usage error of pytest or shellcheck exits 3 or 4 with a wrong documented meaning. Return 1 for any status that test-report did not cause, or state that 3 to 6 can be the command's own status, with the case of pytest's 5 (cli-tool CLI-15, SH-21).
2. run-all-tests.sh:136: no test fails when check stops setting CHECK_FAILED; with that line removed all 21 tests pass (TST-38), and every failed run would report a second failed check. Add a test with a failing check, REPORT_STARTED=1 and the stub of test-report that asserts one check call and the end call.
3. run-all-tests.sh:178-181, 271-274: with write_flake_hosts writing nothing, all 21 tests pass (TST-17, TST-38). Add a component test of check_function "hosts: list" write_flake_hosts FILE with the stub of nix, for a pass (FILE holds the hosts, the check passed) and for STUB_HOSTS_FAIL=1 (exit 1, the FAIL line, only nix's error output).

NIT: the comment of on_exit (line 72) omits the failed check it records; the docstring of tests/component/test_run_all_tests_hosts.py omits check, check_function and on_exit; the test name at line 166 still says "prints the log"; no test checks that check passes --time-limit 7200.

Not run: Nix evaluations and builds, the full test run, a real time-out, ruff and mypy.

Reviewed up to: 732bd87
