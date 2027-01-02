+++
by = "dt-office"
at = 2027-01-02T07:25:27Z
+++

Automatic review of DT-WORKSPACE-TASK-0920 (commits 95c70ba3 and f57c7f40) by the lead dt-office, with code-reviewer (with project-security-review) and document-reviewer in fresh agents. No MAJOR finding; the acceptance is met.

- `wsctl.default.kdl` uses `image shipped="apt-cache"`; `SHIPPED` in cli/wsctl/src/build_services.rs compiles the two files in; the installed folder is read through `shipped::installed`, so only when its version matches (DT-WORKSPACE-TASK-0919). The Debian .install file, the PKGBUILD, the Nix package (which installs what the .install file lists) and install.sh (by glob) install the folder.
- Security: the Dockerfile is the pack's, apart from comments; it publishes only on 127.0.0.1:3142, runs as the host user with the hardening arguments; no secret, path or subprocess change in the Rust code.
- Tests: `cargo test --offline --locked -p wsctl` passed the 222 unit tests (the new `each_build_service_of_the_shipped_settings_is_built_without_a_working_tree` among them), `component_wsctl_cli` (208) and `component_wsctl_install` (5). `component_wsctl_packages` failed 38 of 40 because gpg is missing in the review container, and `pair_wsctl_workspaced` failed 5 of 7 because an older daemon answered; neither is caused by the change. tools/tests/component/test_build_services.py passed 2; check-packaging exited 0.
- DES-0025 0.257, MAN-0014, the changelog fragment, docs/_index.yaml and docs/INDEX.adoc agree; prose-lint, docs-librarian validate, render --check, check-links and check_changelog.py passed.

Six MINOR findings and three NITs go to a follow-up handoff, among them that no check or test confirms the packaged and installed copies of the folder, that the threat model has no entry for the apt cache on the path of the signed-package build, and that 95c70ba3 fails 26 component tests on its own.

Reviewed up to: f57c7f40abbb624bb301813d5da3f8f4c6379841
