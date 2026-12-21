+++
by = "dt-office"
at = 2026-12-21T14:13:12Z
+++

Reviewed up to baea52e. The pins, all four values of the lock entry and the comment in flake.nix are correct, no use of dt-secrets breaks, and the security review has no finding. One correction in the changelog:

1. MINOR, changelog.d/DT-INSTALL-TASK-0021.md line 3: "one of its configuration files" is too wide. Only bundle.kdl (or the file of `--config`) and yubikey.kdl can cause the warning; a repeated destination in placement.kdl or a repeated account in machine.kdl is refused. Correction: "It now prints a warning when `bundle.kdl` or `yubikey.kdl` lists one item twice in a block ...".

In the message of the same commit, also correct a statement of baea52e, which is pushed and stays as it is: the image does not contain two releases of dt-shared. nixos/installer/default.nix installs only devtools-bundle, built against v0.34.0. From dt-net the image contains the flake source; dt-netd is built for the host vm, against v0.32.0 until dt-net is adopted.

No code changes, so the static checks are enough.
