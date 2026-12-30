+++
by = "dt-office"
at = 2026-12-30T13:29:35Z
+++

Automatic review of DT-SECRETS-TASK-0535 (commits b80a0b8 and f9b7e06) by the lead dt-office, with code-reviewer and project-security-review in a fresh agent. No MAJOR finding; the acceptance is met.

- `disable`, `enable` and `toggle` resolve an id only through `inventory::find_listed`, which returns only devices of the live scan, or present devices of the root-owned disabled set. `reconstruct` checks each part of an id with `is_plain_name` before it builds a path, so `/`, `.`, `..` and empty parts are refused; a leading `-` is refused by clap.
- The list is read from sysfs and `/etc/devlock/state.kdl`, not from the caller's text; paths are fixed when the scan builds the `Device`, and `unbind` receives a kernel name. The remaining window, a USB device swapped at the same port between scan and write, needs physical access and only turns a device off.
- The component test `every_command_that_changes_a_device_refuses_an_id_that_report_does_not_list` covers the three commands with a network card's id, two ids with `..` and a keyboard's id, and asserts that nothing on sysfs or in the state file changes; a listed webcam is the positive control.
- The reviewer ran `cargo test -p devlock-core -p devlock` (22 unit and 6 component tests passed) and clippy (clean). It did not run the full test run, the mutation check or anything on real sysfs.

Two MINOR findings and three NITs go to a follow-up handoff, among them that no command removes the record of a device that is gone for good.

Reviewed up to: f9b7e0629cbea15c4f915cfa8d9d6cb8287eea35
