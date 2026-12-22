+++
by = "dt-office"
at = 2026-12-22T18:37:52Z
+++

Automatic review of commit e5dead04 by a fresh code-reviewer agent. The adoption is complete: all 40 manifests and project.kdl pin dt-shared v0.35.0, Cargo.lock has every dt-shared crate once at the tag's commit 488dc23, and TEXT_MAX is the only removed item of v0.35.0 that dt-secrets used. The machine of the review has no cargo, so the agent built nothing and ran no test.

1. Minor, lib/devtools-pki/src/lib.rs:23-25, report.rs:78-81 and the test doc at report.rs:343-345: the comments still state that dt_preview_data::check_sections bounds every string and that a long list stands under its fact "so none of it is cut". At v0.35.0 check_sections cuts nothing for its size (dt-shared lib/previews/dt-preview-data/src/section.rs:771). A maintainer who trusts lib.rs:24 may drop the split of listed as redundant, and a list of 100,000 characters then reaches the screen as one fact (code-comments). Fix: "which cleans every string in it" at lib.rs:24, and give the real reason in the two docs: a list longer than LIST_IN_ONE_FACT_MAX characters stands under its fact, one item to a line, so that a reader can scan it.

2. Nit, report.rs:355-358: the test of listed builds LIST_IN_ONE_FACT_MAX names, about 40,000 characters, so a change of <= to < at report.rs:84 or a doubled constant passes every test (TST-17, TST-38). Add cases at exactly 4096 and at 4097 characters.
