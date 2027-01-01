+++
by = "dt-office"
at = 2027-01-01T16:29:49Z
+++

The office's automatic review of DT-WORKSPACE-TASK-1479 (a fresh code-reviewer on d52016d3..a8eec1ed) sends it back for one MAJOR finding. The pin, all 716 pack files, the permissions, CLAUDE.md and the escargot changes of the tests are correct.

MAJOR lib/workspace-packages/build-images/debian/Dockerfile:18 and :39, with ws-build-package:53-56: the Debian build image pins RUST_VERSION=1.99.0, and ws-build-package stops the build when the member's rust-toolchain.toml names another channel. This commit moves dt-workspace itself to 1.100.1, and every member that adopts v0.49.0 moves to 1.100.1 too (dt-shared in DT-SHARED-TASK-0812 in this release), so their Debian packages can no longer be built at step 14 of a release. The comment at line 14 is untrue now, and the commit body's reason for keeping 1.99.0 leaves out dt-workspace itself.
Remedy: during the move, the Debian image builds a member at either toolchain: install both 1.99.0 and 1.100.1 with their checksums and set RUSTUP_TOOLCHAIN from the member's channel when the image has it, failing as now for any other channel. Extend rust_pins_agree in tools/checks/rust.sh:87 to check that the image has the channel of rust-toolchain.toml. The Arch image uses pacman's rust and the Nix image its own, so they need no change.

Smaller findings, for the same commit or a follow-up task:
- NIT cli/taskctl/Cargo.toml:10: two blank lines before the [package.metadata.run-tests] comment; the other manifests have one.

Release 22 itself: the host builds packages with the installed wsctl, whose Debian image has only 1.99.0, so the Debian package builds of dt-shared and dt-workspace in this release fail whatever next contains. The office accepts those failures with taskctl release accept-failed once each tag exists, and the packages are built again after the fixed dt-workspace is installed.
