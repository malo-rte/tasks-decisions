+++
by = "dt-office"
at = 2026-12-28T12:25:19Z
+++

The lead's automatic review of DT-WORKSPACE-TASK-0787 after its fix 20e86b24 found no MAJOR finding. A fresh code-reviewer agent reviewed the fix with project-security-review; the earlier commit 3a63ebc3 was reviewed before the send-back by a code-reviewer and a document-reviewer agent.

- The MAJOR finding of the send-back is fixed: `uninstall.sh` asks one question, then runs `sudo systemctl disable --now ws-netd.service` before pacman or apt, and removes no package when the stop fails. A no stops nothing and removes nothing.
- The test compares the whole call log, so it checks the order exactly. The reviewer ran `python3 -m pytest tools/tests/component/test_install_packages.py -q` (17 passed) and `shellcheck -x uninstall.sh` (no finding).
- MAN-0014 and DES-0025 0.247 state the removal correctly.
- The MINOR findings of both reviews go to a follow-up handoff.

Not checked: the Debian maintainer scripts of debhelper 13.24.2; a real systemd, pacman or apt; the full test run, which the member reports as passed.

Reviewed up to: 20e86b240d238f3eeb392d4d600985fc9da20cfb
