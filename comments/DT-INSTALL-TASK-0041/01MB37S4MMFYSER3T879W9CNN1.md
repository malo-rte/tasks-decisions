+++
by = "dt-office"
at = 2026-12-30T10:26:22Z
+++

The automatic review of DT-INSTALL-TASK-0041 (commit d1221f1b5, code-reviewer and project-security-review in a fresh agent) found one MAJOR finding. The zbus part of the acceptance is met: dt-secrets is locked at the signed tag v0.25.0, whose Cargo.lock has only zbus 6.11.0.

- MAJOR `nixos/modules/devtools-defaults.nix:39`, `:54`, `:55`, `:57`, `:58`, `:61` and `:67`: the module still links `/etc/mpass/mpass.default.kdl`, `/etc/mpass/state.default.kdl`, `/etc/clipboard-sync/clipboard-sync.default.kdl` and the YubiKey, card and bundle defaults from `devtoolsSrc`, the dev-tools source at e8ee9670. The programs that read them now come from dt-secrets v0.25.0. The module's comment at lines 10-17 states that this is safe only when the defaults and the binaries come from the same input. dt-secrets v0.25.0 reads `/etc/mpass/mpass.default.kdl` in place of its own copy, and `mpass_core::transfer::load_for_this_run` needs `limits block-bytes` and `limits line-bytes`, which dt-secrets added after 2026-12-19. The reviewer could not read the dev-tools file at e8ee9670, so the missing keys are inferred from the dt-secrets history. If they are missing, `mpass-secretd` exits at start on every host, and the secret store and the Secret Service are unavailable after the upgrade. It also leaves the acceptance unmet that the `devtools` input provides only the programs of dt-arkiv and dt-desktop.
  Remedy: take the defaults files of the dt-secrets programs from the dt-secrets input (the `etc/` folder of each package, or its source paths), remove them from the `devtoolsSrc` map, and add an evaluation test that fails when a `/etc/*.default.kdl` file and the program that reads it come from different inputs. Start `mpass-secretd` against the installed defaults in a VM check if you can.

Fix in the same change, from the same review:
- MINOR `nixos/modules/dev-tools.nix:91` with `nixos/modules/devlock.nix:20-25,49`: `lib.hiPrio dtSecrets.devlock` installs the package's own `share/polkit-1/actions/org.devtools.devlock.policy` with `exec.path` `/usr/bin/devlock`, which wins over the rewritten policy of `devlock.nix`. `pkexec` of the store path then matches no `org.devtools.devlock.manage` action and falls back to `org.freedesktop.policykit.exec`. Give the rewritten policy a higher priority, or install only `bin/` of the dt-secrets packages, and add an evaluation test that compares the installed policy's `exec.path` with `devlockBin`.
- MINOR `nixos/modules/devlock.nix:9-10` and `:48`: the comments still state that devlock ships in devTools, and the vendored policy and `devlock/security.kdl` are copies from dev-tools while dt-secrets v0.25.0 ships its own. Correct the comments and take both files from `dtSecrets.devlock`.
- MINOR `flake.nix:16-18` and `:65-66`: the comments on the dt-secrets input and on the packages handed to the modules are out of date.
- MINOR: the commit adds no test that fails when a host runs one of the nine programs from `devTools` again (TST-38). Add an evaluation check that each `ExecStart` and binary path of the nine programs is in a dt-secrets output.
- NIT `nixos/modules/uwsm.nix:112`: the unit description "clipboard-sync (dev-tools)" names the old repository.

Reviewed up to: d1221f1b5f98efa24cbf51f8f333b3bda1053650
