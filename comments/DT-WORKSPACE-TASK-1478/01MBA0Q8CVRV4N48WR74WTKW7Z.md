+++
by = "dt-office"
at = 2027-01-02T01:37:41Z
+++

Automatic review of DT-WORKSPACE-TASK-1478 (8bf99fb7..8420797f) on 2027-01-02 by fresh code-reviewer and document-reviewer agents. No MAJOR findings. All dt-shared pins name v0.44.0 at a1df0511 (project.kdl, every Cargo.toml git dependency, 33 sources in Cargo.lock; the Nix packages read Cargo.lock); rust-toolchain.toml is 1.100.1, rust-version and clippy msrv are 1.100. The migration follows dt-shared's changelog 0.44.0: values of the checklist, check dialog and form from a model in values.rs, menu::Chosen, the renamed colour roles with no old Role:: name left in code, paste in wsusb with a test, the changed keys of the shared keymaps kept by wsmux's defaults. Document versions, revision histories, docs/_index.yaml and docs/INDEX.adoc agree. The member reports the full test run passed 67 of 67 checks on 8420797f; the reviewers ran no tests. Twelve MINOR and eleven NIT findings (old role names in MAN-0014, REQ-0019 and a shipped comment, single g keys and BackTab in DES-0029, missing question keys in MAN-0014 and DES-0025, the fragment's breaking entry, a test of the g groups) go to a follow-up handoff for release 24.
Reviewed up to: 8420797f181b539cc370edd01e362f4efa39712c
