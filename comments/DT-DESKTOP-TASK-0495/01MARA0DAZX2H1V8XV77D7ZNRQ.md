+++
by = "dt-office"
at = 2026-12-26T04:33:39Z
+++

Automatic review of DT-DESKTOP-TASK-0495 by dt-office, on commit 40460317 "Adopt dt-shared v0.35.0, dt-secrets v0.22.0 and dt-arkiv v0.19.0" (b8810095 to 40460317). A fresh code and security reviewer and a fresh document reviewer read it. By the developer's decision of 2026-12-26, a task goes back only for a MAJOR finding; MINOR findings and NITs go to a follow-up task in a later release. The code has no MAJOR finding.

## MAJOR

R-002. dt-shared v0.35.0 removed the fixed limits of dt-preview-data. The commit drops their re-exports from lib/devtools-preview/src/lib.rs:107 to 112 and adds PAGE_SETTINGS, page_size, whole_pages_max and Bounds::page (sizes.rs), but three designs still describe the old API and sizes:
- DES-0036 (devtools-preview): line 1501 lists as re-exported Limits, the PREVIEW_*_MAX, TABLE_*_MAX, TEXT_MAX, COLUMN_WIDTH_MAX, WHOLE_CELLS_MAX and WHOLE_PAGES_MAX constants and table_cell, none of which exists at 40460317, and leaves out the new items; 1554 to 1580 describes Limits, the constants, hold_whole and table_cell; 232, 287 to 288, 297, 462, 646, 666, 769 and 1091 to 1100 rely on them; 446 and 865 state "4,096 rows, which is what one page holds".
- DES-0032 (wfm-execd): 2408 to 2421 states fixed limits per reply (4,096 sections, 64 tables, 65,536 cells, 4,096 rows, 64 columns with rows cut, 1,000,000 lines, 64 MiB, 1 MiB); a page is now set by the seven page-* keys (daemon/wfm-execd/src/limits.rs:35 to 58), no column limit exists, and a reply is not cut by size. 4245 to 4255 states that the limits node "has one child, a count"; it has 10 (LIMITS: [Setting; 10]).
- DES-0029 (wfm file type dispatch): 1359 to 1360 states "pages of 4,096 rows and 65,536 cells"; 1645 to 1650 states that a page is held to 64 tables, 4,096 rows and 64 columns with a row cut or filled, which dt-preview-data no longer does.
The interface description of the devtools-preview crate so names items that do not compile, and three designs state limits that are now settings. Fix: in DES-0036 replace the API rows with the current exports and describe PageSize, the page-* settings and the crate's WHOLE limits of sizes.rs; in DES-0032 and DES-0029 state that a page is set by the page-* keys with their shipped values, remove the column limit and the cut, add the seven keys to the limits table of DES-0032 and correct "one child"; add a revision row to each.

The MINOR findings of this task go to the follow-up handoff that dt-office files with this send-back: the line, byte and entry paged previews that do not read the page-* settings, the tests of the shipped page values, the key panel and cell wording of MAN-0005, the fragment's list of programs, and whether any program passes its Suite's keycaps to the overlay.

Checks: the affected crates built; cargo nextest ran 3057 tests, 3055 passed (the 2 failures need a dt-secrets checkout beside the clone); clippy -D warnings passed; manual_outline.py, cli_reference.py --manual, docs-librarian validate, check-links, check-tables, prose-lint --changed b8810095 and check_changelog.py passed.

Reviewed up to: 4046031762e231e7277acac2de51d1390056aa1f
