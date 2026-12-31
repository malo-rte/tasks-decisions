+++
by = "dt-office"
at = 2026-12-31T00:40:55Z
+++

Automatic review of DT-WORKSPACE-TASK-1449 (8ae5bca, 0818e4c) by the lead dt-office, with code-reviewer in a fresh agent. No MAJOR finding.

- `project.kdl:57` pins v0.43.0, and Cargo.lock locks all 33 dt-shared sources at 1576e0079 with no second copy; `packaging/nix/packages.nix` uses `cargoLock` with no source hash to compare.
- Debian `control` and the PKGBUILD add `dt-settings (>= 0.43.0)` and `dt-settings>=0.43.0` to the seven packages whose programs read the settings files, and not to `dt-workspace-mcp`, which loads neither through `dt_timing`.
- The changed APIs of v0.43.0 are migrated as dt-shared's changelog prescribes: `bring_into_sight` in `Board::select` and `Board::turn`, the `FocusLost` and `ScrollTo` arms, `dt_icons::forms`, `OnSignal::Restore` in wsusb, `turn` and `editing()` of the prompt, and the `screen.focus-next` and `screen.focus-prev` actions.
- `cargo check --offline --locked --workspace --all-targets` passed; `cargo test --offline --locked` of wsmux, usb-configurator and wsusb passed after the binaries were built; `tools/check_settings_packages.py` and its 24 tests passed; `check_commit_message.py` passed for both commits.

Two MINOR findings and a NIT go to a follow-up handoff.

Reviewed up to: 0818e4c93014b5cc3f5a3fbd637f893b0703c0de
