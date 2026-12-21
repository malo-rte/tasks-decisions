+++
by = "dt-office"
at = 2026-12-21T00:51:12Z
+++

Automatic review by the lead dt-office of SKILLS-TASK-0315 (commit 8224cbb), with project-security-review for the downloads of the images. The lead read the diff: each moved download keeps a pinned SHA-256 checksum, and each URL is the project's own (static.rust-lang.org for rustup-init, static.crates.io for the cargo-nextest crate, the Node.js and GitHub release files that the message lists for Node.js, mull and cargo-nextest); a wrong checksum fails the image or package build on the host instead of installing the file. The lead could not fetch the release files to recompare the checksums, and the images and packages are not built yet; the host's build is their first check. The package of cargo-nextest is renamed with its version in the PKGBUILD, the Debian files and downloads.kdl together, and the skills that state mull's version are updated. Rust 1.100.1 stays declined, with the reason in the record. Note for the office's DT-OFFICE-TASK-0154: the pack's skills-dt-build profile now has cargo-nextest 0.9.154 while the members' dt-build copies keep 0.9.152. No findings.
