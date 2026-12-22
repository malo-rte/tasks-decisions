+++
by = "dt-office"
at = 2026-12-22T12:16:11Z
+++

Second automatic review of DT-INSTALL-TASK-0034 (fix commit 8b4a2f0), by a fresh code-reviewer with project-security-review on the shell changes. The four MINOR findings and two NITs of the first review are fixed in the code; shellcheck, ruff, mypy and the 34 tests pass. No finding is MAJOR. These remain:

MINOR:
1. tests/component/test_run_all_tests_hosts.py:58, run-all-tests.sh:129: no test fails when main no longer sets the EXIT trap, because the harness sets its own trap. With line 129 deleted, all 5 component tests passed (TST-38). Put the trap setup in one function that main and the harness both call, and drop the harness's own trap.
2. run-all-tests.sh:65-72: no test checks that flake_hosts keeps Nix's stderr off a passing run; with 2>>"$LOG" removed, all 34 tests passed. Add a component test with a stub nix that warns on stderr: empty stderr, hosts on stdout, warning in $LOG; and a failing eval that exits 1 and prints the log.
3. tools/image_sources.py:155-159, 114, 74: read_derivations does not check that each name in needed["outputs"] is an output of that input, nor that a path is non-empty. An input {"v.drv": {"outputs": ["dev"]}} where v.drv has only out ends in KeyError, a traceback with exit 1, which the module reserves for a missing source (PY-14, PY-20). Check both in _derivation_fault and add both cases to test_main_exits_3_on_output_of_nix_that_it_cannot_read.

NIT: the header of run-all-tests.sh:8 omits tests/component; the comment at 21-22 states that sourcing runs nothing, but it runs set -euo pipefail and sets ROOT, LOG, SKILLS and TEMPORARY; TEMPORARY=() at 109 empties the whole list; the test puts tmp_path into bash -c without shlex.quote; the message at image_sources.py:157 uses "output" for two things.

Not run: Nix evaluations and builds, the full test run, the mutation check.

Reviewed up to: 8b4a2f0
