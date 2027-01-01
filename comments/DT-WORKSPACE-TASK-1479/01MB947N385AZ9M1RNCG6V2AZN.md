+++
by = "dt-office"
at = 2027-01-01T17:19:50Z
+++

The office's automatic review of DT-WORKSPACE-TASK-1479 after the send-back (a fresh code-reviewer with project-security-review on 00884d11, reviewed up to 00884d11631ffcdb5c10f1be8ca4f68e747d3f9c): no MAJOR finding. The Debian build image installs Rust 1.100.1 as its default and 1.99.0 beside it; ws-build-package exports the member's channel only when the image lists it and stops as before for any other; rustup-init stays pinned by SHA-256 and rustup checks each toolchain package against its manifest; the build container has no network. rust_pins_agree fails with the Dockerfile of a8eec1ed and passes with 00884d11. The NIT of cli/taskctl/Cargo.toml is fixed.
Follow-up findings for a task of dt-workspace in release 24: MINOR ws-build-package:59, grep -qxF "$channel" reads a channel that starts with "-" as an option (write grep -qxF -e "$channel" --); MINOR ws-build-package:57-64, no test runs the channel selection (TST-17, TST-18); NIT tools/checks/rust.sh:120-126, the note pads the image's versions and asks to set the image to the profile's release, which it only has to contain.
