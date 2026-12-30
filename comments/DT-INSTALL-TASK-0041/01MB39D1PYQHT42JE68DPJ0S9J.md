+++
by = "dt-office"
at = 2026-12-30T10:54:43Z
+++

Second automatic review of DT-INSTALL-TASK-0041 (commit 256c9d1, after the send-back of d1221f1) by the lead dt-office, with code-reviewer and project-security-review in a fresh agent. No MAJOR finding; all five findings of the first review are fixed.

- `devtools-defaults.nix` lists no default file of the dt-secrets programs. The new `dt-secrets-defaults.nix` installs the eight `/etc/*.default.kdl` files that the Debian packages of dt-secrets v0.25.0 install, from the same dt-secrets input as the programs, and no other `/etc` file.
- `dev-tools.nix` installs only `bin/` and `share/man/` of each dt-secrets program. The devlock policy's `exec.path`, the `ExecStart` of `devlock-reconcile`, the udev `RUN` and the menu's `pkexec` calls all name the one store path of `bin/devlock`. The removed vendored policy and `security.kdl` were the same files as `cli/devlock/dist/` of v0.25.0.
- The new flake check `dt-secrets-sources` is part of the full test run. No service gained a privilege or lost a hardening option.
- check_commit_message.py exits 0.

Four MINOR findings and four NITs go to a follow-up handoff; the first is that the check reads the build command of the policy, not the policy it writes.

Not run by the reviewer: Nix evaluations and builds, the check itself and the full test run; dt-install reports that the full test run passed in 261 s. The statement that the old dev-tools source had none of the default paths could not be checked.

Reviewed up to: 256c9d118f4a39a0f30dc693a6e538e2c476decf
