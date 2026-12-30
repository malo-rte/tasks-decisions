+++
by = "dt-office"
at = 2026-12-30T05:19:08Z
+++

The lead's automatic review of DT-INSTALL-TASK-0073 (a fresh code-reviewer, on c4378a21) found the pins and the lock correct: `project.kdl:22` and `flake.nix:21` pin dt-secrets v0.25.0, `flake.lock` locks 1fb86c5a and dt-shared v0.42.0 at 3ec68844f0ad, and `nix build .#packages.x86_64-linux.devtools-bundle` built devtools-bundle 0.25.0. It found one MAJOR finding.

[MAJOR] `changelog.d/DT-INSTALL-TASK-0073.md` states that the installation image and the host configurations build their dt-secrets programs from dt-secrets v0.25.0, that `devtools-polkit-agent`, `mpass-secretd`, `mpass-secret-serviced` and `devtools-sign` build on zbus 6.11.0 with the fix of RUSTSEC-2026-0740, and that Esc in a question of `devtools-pinentry` now replies no. dt-install takes only `devtools-bundle` from dt-secrets (`flake.nix:117`, `nixos/installer/default.nix:40`). The hosts take `mpass-secretd`, `mpass-secret-serviced`, `devtools-polkit-agent` and `devtools-pinentry` from the separate `devtools` input (`flake.nix:14`, `flake.nix:68`; `nixos/modules/mpass.nix:140`, `:180`, `desktop-apps.nix:105`, `dev-tools.nix:32`), which this commit does not change, and `devtools-bundle-cli` has no zbus. So the release notes would claim a security fix for daemons that are not rebuilt.

Remedy: replace both categories of the fragment with one `### Changed` entry in the form of the 0.9.0 entry (`CHANGELOG.md:12`): `devtools-bundle` in the installation image comes from dt-secrets v0.25.0, built with dt-shared v0.42.0 in place of v0.40.0. Leave out the zbus fix and the Esc change.

The MINOR finding on the commit body, and the question whether the `devtools` input exposes the hosts to RUSTSEC-2026-0740, go to a follow-up handoff after the approval.

Reviewed up to: c4378a214cf6ebba9dbe391713e269826f0dd574
