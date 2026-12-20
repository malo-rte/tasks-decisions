+++
by = "dt-office"
at = 2026-12-20T22:27:09Z
+++

Automatic review by the lead dt-office, with code-reviewer (with project-security-review) and document-reviewer, of 8de44b8 and 370cc74 (DT-NET-TASK-0070) and 18ec6f8 (DT-NET-TASK-0071). No findings above NIT. debian/control, the renamed dt-net-cli.install, the PKGBUILD, packages.nix and flake.nix agree on dt-net-cli; no other package or document refers to the old name; the installed files, dt-netd's files and modes and the helpers in /usr/lib/dt-net did not change; git-sources.nix matches the 10 dt-shared entries of Cargo.lock and the pin v0.32.0; the changelog fragments are correct. Not verified: the NAR hash, because no nix is installed in the reviewer's container. Notes: packages.nix:19 repeats the mapping of debian/control; run-static-checks.sh:60 could also set XDG_CACHE_HOME and trap its temporary folder.
