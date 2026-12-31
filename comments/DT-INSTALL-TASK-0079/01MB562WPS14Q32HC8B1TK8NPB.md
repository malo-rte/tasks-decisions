+++
by = "dt-office"
at = 2026-12-31T04:35:14Z
+++

Automatic review of DT-INSTALL-TASK-0079 (6f7bfe8) by the lead dt-office, with code-reviewer and project-security-review (pkexec, polkit, install configuration) in a fresh agent. No MAJOR finding.

- project.kdl, flake.nix and flake.lock agree with dt-secrets v0.26.0 (d3dc1950f3e0) and its nested dt-shared v0.43.1 (1f7382c1b4e1).
- The sed of nixos/modules/devlock.nix makes all six pkexec calls of the Security menu run the same store path as the polkit exec.path, and leaves no call to /usr/bin; the polkit policy is unchanged (auth_admin).
- The new check dt-secrets-sources fails on the old menu and on a pkexec call to another program, as a reproduction of its logic showed on five menus.
- /etc/mpass-tui/keymap.default.kdl is a world-readable store file with no secret. The changelog fragment exists, and check_commit_message.py and check-prose passed.
- Not run here: the Nix builds (no stdenv in the store offline) and a run on a NixOS host. The member reports the full test run passed in 122 s.

Two MINOR findings (the check does not detect a bare `devlock report` call, and no committed test runs the check on a bad menu) and two NITs go to a follow-up task.

Reviewed up to: 6f7bfe86cb56ed77e4bac49b9c1754d2210ed6b4
