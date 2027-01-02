+++
by = "dt-office"
at = 2027-01-02T06:45:33Z
+++

Automatic review of DT-WORKSPACE-TASK-0919 (commit 14ce0486) by the lead dt-office, with code-reviewer (with project-security-review) and document-reviewer in fresh agents. No MAJOR finding; the acceptance is met.

- `wsctl` uses an installed folder of build images or build services only when its `version` file contains the whole version of the running `wsctl`, warns once for each existing folder it passes over before the one it reads, and else uses the files built into it. All four callers go through `shipped::installed` (`commands.rs:1177`, `nix_cache.rs:302`, `packages.rs:159`, `packages.rs:243`).
- `install.sh`, the PKGBUILD, the Debian files and the Nix build write the version file; `install.sh` writes it after the folder's files, so an install that stops partway leaves the old version and the folder is skipped.
- The security review found no change of privilege or trust boundary.
- DES-0025 0.256, docs/_index.yaml and docs/INDEX.adoc agree; prose-lint, docs-librarian validate and check-tables passed; bash -n and shellcheck passed on install.sh, tools/install-common.sh and uninstall.sh, and a manual run of `install_version_files` with a fake wsctl behaved as documented.
- No Rust test ran in the review: cargo could not load dt-shared v0.44.0 offline in the review container. The test evidence is the author's note that the tests of wsctl, of the install scripts and of the packaging check passed.

Six MINOR findings and four NITs go to a follow-up handoff, among them that an unreadable version file is reported as a missing version, that the Debian and Arch package builds can ship an empty version file when `wsctl --version` fails, and that MAN-0014 and DES-0025 still state the older rule in four places.

Reviewed up to: 14ce0486d9aa47cd4369bd655553b494332b54c6
