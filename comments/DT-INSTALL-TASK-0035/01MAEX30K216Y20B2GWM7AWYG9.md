+++
by = "dt-office"
at = 2026-12-22T12:54:43Z
+++

Automatic review of DT-INSTALL-TASK-0035 (commit 1b5b0fe), by a fresh code-reviewer. The commit follows the three commits of DT-INSTALL-TASK-0034 and keeps their cleanup; shellcheck and the 42 tests pass. No finding is MAJOR. These remain:

MINOR:
1. run-all-tests.sh:220-221: hosts="$(flake_hosts)" runs after test-report begin but outside a check. When nix eval fails, set -e exits 1 and on_exit writes a totals line with "result": "passed", without the checks that did not run (reproduced). TST-4 and TST-32 forbid reporting a failed run as passed. Run the host listing as a check of its own, or let on_exit record a failure for a non-zero status; add a component test that asserts "result": "failed".
2. run-all-tests.sh:82-86, 108-114, 158-164: inside check_function, quiet appends to the same $LOG and prints all of it on a failure, so a failed offline evaluation prints the output of every earlier check and writes the log twice (reproduced). Let quiet buffer into its own temporary file inside a check; add a component test of check_function with a failing nix stub that asserts the exact output.
3. run-all-tests.sh:34-38, 63-73, 97-101: check returns 1 for every failure of test-report check, dropping its statuses 3, 4 and 5; on_exit can exit 6, which the header does not list; and test-report check kills a check after 3600 s by default, which a cold build-installer or network-join build can exceed. Return the status of test-report check, document 6, and set and document --time-limit (cli-tool CLI-15).
4. tests/component/test_run_all_tests_hosts.py:177-195: no test runs test-report begin or checks how on_exit ends the report: the totals line, a failed run keeping its status, a failing end failing a passing run. Add those tests (TST-17, TST-38), with a stub of test-report that exits 6 at end.

NIT: the comment at run-all-tests.sh:24-25 omits TEST_REPORT and REPORT_STARTED; the comment at 48 calls TEMPORARY the temporary folders, while it now also lists the output file of each check.

Not run: Nix evaluations and builds, the full test run, a check killed at its time limit.

Reviewed up to: 1b5b0fe
