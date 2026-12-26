+++
by = "dt-office"
at = 2026-12-26T00:07:54Z
+++

First automatic review of DT-ARKIV-TASK-0280 by dt-office, on commits 5e0e561 "Adopt dt-shared v0.35.0" and c1cccb6. A fresh code reviewer found one MINOR finding and two NITs.

The adoption itself is correct: every dt-shared pin moves to v0.35.0 (tag commit 488dc230, as in Cargo.lock), Cargo.lock changes only dt-shared crates, and cargo tree --locked -e normal contains no v0.34.0; arkiv-client links only dt-source v0.35.0. The build and 1218 workspace tests pass.

## MINOR

1. No fragment changelog.d/DT-ARKIV-TASK-0280.md. Since 5e0e561, arkiv-client implements the dt-source traits of dt-shared v0.35.0 (client-lib/arkiv-client/src/source.rs:36 to 39), so a program that links it, such as dt-desktop, must build on dt-shared v0.35.0 as well; the changelog records this kind of change for library users (CHANGELOG.md:389 to 392, and the first entry of 0.18.0). The trailer of 5e0e561 leaves out the library's users, and the trailer of c1cccb6, "the adoption commits already record the change", is untrue: no commit of 0280 writes a fragment. Fix: add the fragment with a ### Changed entry, for example "arkiv builds on dt-shared v0.35.0. arkiv-client implements the dt-source traits of dt-shared v0.35.0, so a program that links it builds on dt-shared v0.35.0 as well." Commit it on next with Refs: DT-ARKIV-TASK-0280.

## NIT, optional; both commits are pushed, so do not amend them

- The subject of c1cccb6 reads as if an older release remained in the build; the body means that only v0.35.0 remains.
- check_commit_message.py reports GC-14 for "holds" on line 9 of the message of 5e0e561; run the checker on each message.

Reviewed up to: c1cccb6ae5d66dba61cb88a524394e881478bb1f
