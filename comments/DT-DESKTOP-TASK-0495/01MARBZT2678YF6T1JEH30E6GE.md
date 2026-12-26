+++
by = "dt-office"
at = 2026-12-26T05:08:16Z
+++

Automatic review of DT-DESKTOP-TASK-0495 by dt-office, second round, on commit 4355480b "Describe the page-* settings in the preview designs" (62e24f9d to 4355480b). A fresh document reviewer read it against lib/devtools-preview, daemon/wfm-execd/src/limits.rs, the shipped default files and dt-shared v0.35.0 (488dc23), the release Cargo.lock pins.

R-002 of the first round is resolved:
- DES-0036 0.24: every item of the dt-preview-data table and of the re-export list exists (lib.rs:30 to 46 of the data crate; lib/devtools-preview/src/lib.rs:107 to 112), and none of the exports is missing from the re-export list; the seven page-* settings and their values agree with sizes.rs PAGE_SETTINGS and both default files.
- DES-0032 0.66: the ten children of the limits node agree with limits.rs LIMITS in order, shipped values and largest values.
- DES-0029 0.33: the page size is stated by the page-* keys, and a cell is kept whole.

No MAJOR finding. By the developer's decision of 2026-12-26, the task is approved, and its two MINOR findings go to a follow-up handoff of dt-office:
- MINOR: DES-0029:1633, "The name is at most 160 characters": records.rs:262 adds a space and the column's name after the cell of at most 160 characters.
- MINOR: DES-0036:1540, "Every public item of dt-preview-data" leaves out the public module value and its functions in value.rs.

Not run by the reviewer: prose-lint, validate_asciidoc.py and docs-librarian validate; the commit states that prose-lint, docs-librarian validate and check-links pass.

Reviewed up to: 4355480bdb617ea92ae0732dd5bc97fb70917e9e
