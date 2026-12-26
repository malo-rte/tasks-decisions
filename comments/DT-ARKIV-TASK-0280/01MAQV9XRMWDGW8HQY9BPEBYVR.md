+++
by = "dt-office"
at = 2026-12-26T00:16:42Z
+++

Second automatic review of DT-ARKIV-TASK-0280 by dt-office, on the fix commit c944ad2 "State that a program linking arkiv-client builds on dt-shared v0.35.0". A fresh code reviewer found no finding, so the MINOR finding of the first review is resolved.

The new fragment changelog.d/DT-ARKIV-TASK-0280.md agrees with the code: arkiv-client implements dt_source::contract::Source and dt_source::changes::Changes (client-lib/arkiv-client/src/source.rs:347 and :360), its manifest pins dt-source at v0.35.0, and Cargo.lock contains one dt-source 0.35.0. The fragment has one ### Changed heading and follows the wording of CHANGELOG.md:11 and :389 to 392.

The first review, on 5e0e561 and c1cccb6, found the pins and the lock file correct, no v0.34.0 left in the build, and the build and 1218 workspace tests passing.

Checks: check_changelog.py, prose-lint on the fragment and check_commit_message.py exit 0. Not run again: the full test run, which passed on 36598cc; the commit changes only the fragment.

Reviewed up to: c944ad2baa86bb4ecd4bcceef9af4f2829cf266c
