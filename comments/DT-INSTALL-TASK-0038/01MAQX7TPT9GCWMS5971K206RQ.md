+++
by = "dt-office"
at = 2026-12-26T00:50:31Z
+++

First automatic review of DT-INSTALL-TASK-0038 by dt-office, on commit 75598db "Adopt the release v0.11.0 of dt-net". A fresh code reviewer found one MINOR finding and one NIT.

The adoption itself is correct: project.kdl and flake.nix move only dt-net from v0.10.1 to v0.11.0, and flake.lock changes only the dt-net node, at 9620c997, the commit of v0.11.0. dt-net declares the same flake inputs at both tags, so the lock needs no new node; its Cargo dependency dt-shared is pinned at 488dc230 in packaging/nix/git-sources.nix, the same commit as dt-install's dt-shared node. The manual nix store add of dt-shared is older than this change and documented in tools/build-installer.sh.

## MINOR

1. changelog.d/DT-INSTALL-TASK-0038.md line 3 overstates where the change applies. Only nixos/hosts/vm/network.nix:10 enables services.dt-netd; laptop and workstation import the module but do not run dt-netd, and CHANGELOG.md line 13 writes "The host vm runs dt-netd". The retry once an hour applies to 802.1X Wi-Fi joins that iwd refuses (dt-net CHANGELOG.md at v0.11.0, Changed), not to the vm's wired 802.1X profile test-wired. Fix: write "The host vm runs dt-netd of dt-net v0.11.0" and "an 802.1X Wi-Fi network".

## NIT, optional

- The commit message names modules/dt-net-profiles.nix; the file is nixos/modules/dt-net-profiles.nix, and the service comes from dt-net's NixOS module.

Checks: check_changelog.py, check_commit_message.py and prose-lint on the fragment exit 0. Not checked without Nix: the lock's narHash, the build and the system test; the full test run is accepted as the commit states it.

Reviewed up to: 75598dba521efcdf715758320fe6ba99cd91375c
