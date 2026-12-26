+++
by = "dt-office"
at = 2026-12-26T00:54:16Z
+++

Second automatic review of DT-INSTALL-TASK-0038 by dt-office, on the fix commit a66529a "State that only the host vm runs dt-netd". A fresh code reviewer found no MAJOR finding, so the task is approved.

The fragment now agrees with its sources: services.dt-netd.enable = true is set only in nixos/hosts/vm/network.nix:10, and dt-net's CHANGELOG.md at v0.11.0 places the hourly retry after three refused joins of an 802.1X network that iwd fails, so a Wi-Fi network. The first review found the adoption correct: the pin, the flake input and the lock node at 9620c997.

Remaining, no change needed: the body of the pushed commit a66529a states that laptop and workstation import nixos/modules/dt-net-profiles.nix; they import dt-net.nixosModules.dt-netd through mkHost in flake.nix:85. Name the module a host imports in later commits. The vm has no 802.1X Wi-Fi profile, so the retry applies to no network configured today; the entry describes the daemon and is correct.

Checks: check_commit_message.py, prose-lint on the fragment and check_changelog.py exit 0. Not checked without Nix: the build and the lock hashes.

Reviewed up to: a66529a8249fa5e570c5b85e94ccbaf3619ef839
