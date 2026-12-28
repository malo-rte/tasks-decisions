+++
by = "dt-office"
at = 2026-12-28T11:48:57Z
+++

MAJOR finding of the lead's automatic review of commit 3a63ebc3 of DT-WORKSPACE-TASK-0787.

`./uninstall.sh ws-netd` removes the package dt-ws-netd but leaves its root helper running and enabled. MAN-0014 line 1905 offers it as a way to remove the helper. In `uninstall.sh`, the main loop (lines 354 to 375) puts ws-netd in `packaged`, because `package_is_installed dt-ws-netd` is true. `stop_program` (lines 199 to 207) stops only `wsidle`, `wswatch` and `workspaced`. `remove_packages` then runs `pacman -R` or `apt-get remove`. Only `remove_root_files` runs `systemctl disable --now ws-netd.service`, and it runs only for an install from source (`root_installed`).

Failure scenario: root enabled the packaged helper as MAN-0014 instructs, then the developer runs `./uninstall.sh ws-netd` on Arch. pacman stops no service and removes no enable link, so ws-netd goes on running as root with CAP_SYS_ADMIN, CAP_NET_ADMIN and CAP_SYS_PTRACE from its deleted program, and serves the users' sockets after the developer was told it is removed. The link in `/etc/systemd/system/multi-user.target.wants/` points at a unit that no longer exists. On Debian, what the maintainer scripts of `dh_installsystemd --no-enable --no-start` do on removal is unverified.

Fix:
- In `uninstall.sh`, run `sudo systemctl disable --now ws-netd.service`, after the person's yes as `remove_root_files` does, before the package dt-ws-netd is removed.
- Add a case to `tools/tests/component/test_install_packages.py` in which an installed dt-ws-netd is removed and the fake `systemctl` records `disable --now ws-netd.service` before the call of pacman or apt.
- Check and state what the Debian package does on removal.

Smaller findings of the same review go to a follow-up handoff.

Reviewed up to: 3a63ebc36c3a6d14fac60f86b2984d3b0cf1fc83
