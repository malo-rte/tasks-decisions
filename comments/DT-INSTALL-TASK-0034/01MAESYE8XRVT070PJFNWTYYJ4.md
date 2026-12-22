+++
by = "dt-office"
at = 2026-12-22T11:59:47Z
+++

Automatic review of DT-INSTALL-TASK-0034 (commit d860048), by a fresh code-reviewer with project-security-review on the shell changes. All ten points of the task are fixed, and the 11 new unit tests fail before the change and pass with it. No document under docs/ changed. These findings remain:

MINOR:
1. run-all-tests.sh:72-86: evaluate_offline leaves its two mktemp -d folders in /tmp when nix flake archive or the offline nix eval fails, because set -e ends the script before the rm -rf (SH-23). Remove them on the failure path too, for example with an EXIT trap that main sets; a RETURN trap does not run when set -e exits.
2. run-all-tests.sh:51-54, 131: flake_hosts runs nix eval outside the quiet wrapper, so a passing run prints Nix's stderr, such as "Git tree ... is dirty" (TST-1, TST-2). Send its stderr to $LOG and print the log only on a failure.
3. run-all-tests.sh:58-67, 72-86: no test checks that check_known_hosts fails on a KNOWN_HOSTS that differs from the flake's hosts, or that evaluate_offline fails on an evaluation that fetches a source (the acceptance of point 4, TST-38). Make the functions sourceable, pass the path of run-install.sh as an argument, and add a component test for a matching and a differing KNOWN_HOSTS.
4. tools/image_sources.py:187: the except in check also catches TypeError and AttributeError, so a defect of the check itself is reported as unreadable Nix output with exit 3 and no traceback (PY-20). Convert the output of nix derivation show into a typed form in one place and raise CheckError there; then drop TypeError, or write the traceback to the log.

NIT:
- tools/image_sources.py:208: a URL that does not parse, or a fetch without a URL, prints under "the installation fetches a source that the image lacks"; use a neutral prefix.
- nixos/installer/default.nix:8 and run-all-tests.sh:14: the rewritten comments have lines of 113 and 96 characters; wrap them near 78.

Not run by the review: Nix evaluations and builds, the full test run, ruff, mypy, shellcheck and the mutation check.

Reviewed up to: d860048
