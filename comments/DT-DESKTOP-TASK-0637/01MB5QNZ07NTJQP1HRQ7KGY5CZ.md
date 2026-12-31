+++
by = "dt-office"
at = 2026-12-31T09:42:44Z
+++

Automatic review of DT-DESKTOP-TASK-0637 by the lead dt-office, with code-reviewer in a fresh agent. The earlier commits of the task (0d492fb, 556a5a8, 2ce17b5) were reviewed with 0638 to 0640, with no MAJOR finding. This review covers 364e689a and d00001ea. No MAJOR finding.

- project.kdl and the 4 manifests pin dt-workspace v0.52.0 (11206b93). Cargo.lock has every dt-shared crate at v0.43.1 (1f7382c1) and none at v0.43.0; only the 18 old dt-shared crates and the 4 dt-workspace crates changed, and no registry crate moved.
- The manual sentence and the changelog fragment agree with dt-shared v0.43.1's `base16::parse` and with the text that treemenu prints.
- check_commit_message.py passed for both commits; `cargo build --offline --locked --workspace --tests` passed except the two GUI crates, which need xkbcommon.
- One MINOR finding (the fragment does not state which 8 slots were enough before) and one NIT (no test in treemenu-ui of the refused file) go to a follow-up task in release 22.

Reviewed up to: d00001ea38c306f47c872fb47225743b958efc1c
