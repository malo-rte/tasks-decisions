+++
by = "dt-office"
at = 2026-12-22T04:42:28Z
+++

Second automatic review of DT-SECRETS-TASK-0490 (fix commit c6b9b29), by a fresh code-reviewer with project-security-review and a fresh document-reviewer. Reviewed up to: c6b9b297cf017438ba7903f60ccfdf9d848c091a.

Every finding of the first review is fixed, except the size of the stop below. The code reviewer ran pytest on tools/test_nothing_to_document.py and tools/test_timing_bounds.py (57 tests passed); neither reviewer ran cargo or the daemon.

MAJOR:
1. DES-0001:2610-2611: the transfer table states "No limit" in the column "Most bytes the receiver stores" for the Request row, while the text below it, the error table (2787) and the row at 197-199 state that the daemon stops a request. A client implementer reads the table. Write the stop there with a reference to <<blocks>>.

MINOR:
2. protocol/mpass-proto/src/transfer.rs:480-492 (largest_request), DES-0001:2634-2641, ARCH-0002:2405, mpass.default.kdl:357-359: the stop is six times larger than any request needs, and its reason is not true. No request contains a stored file as a JSON string: WriteRequest.secret is a Secret object, encoded with the same serde_json encoding as the stored plaintext (lib/mpass-core/src/secret.rs:316-319); SET-FIELDS values and SSH keys are JSON strings on both sides; ATTACH-ADD data has its own transfer under receive_stored. A servable request is at most blob-bytes plus the request line. "A request writes to one file at most" is also untrue (INSERT rewrites the entry and the index, REKEY every file); a request's data is stored in one file. Make largest_request `blob-bytes + line-bytes`, about 32 MiB as shipped instead of 192 MiB, and update the comment, DES-0001, ARCH-0002, the KDL comment, the changelog and the expected value in tests/component_mpass_secretd_blocks.rs:249. The residual risk over 64 connections then falls from about 12 GiB to about 2 GiB.
3. lib/mpass-core/src/config.rs:387-389, the test text in lib/mpass-core/src/transfer.rs:174-176 and the comment at config.rs:366: the error for a removed setting states that "no setting limits their size", which is no longer true for a request. Write that no setting of its own limits them and that `blob-bytes` sets the longest request, and update the test.
4. Wherever a phrase like "six times `limits blob-bytes` and `limits line-bytes`" remains after point 2, it reads as a product of the sum; DES-0001 197-198, 2635-2636, 2787-2788, 3054-3055, 3276-3278, MAN-0003 4508, ARCH-0002 2406-2407, mpass.default.kdl 122-123 and the changelog line 3. State the sum plainly.
5. The body of c6b9b29 repeats the false premise of six bytes for each byte; correct it in the next commit (no amend; next is pushed).

NIT:
- DES-0001:2649-2650: write "the largest request above limits what one request makes the daemon keep".
- changelog.d/DT-SECRETS-TASK-0490.md:7: quote the error as "`limits <name>` was removed", since a file with only reply-bytes gets that name.

Open for the developer, not a finding to fix: the residual memory use by a same-user program, recorded in DES-0001:3052-3061 and ARCH-0002:2402-2412, needs the owner's acceptance. The read deadline before receive_request stays in DT-SECRETS-TASK-0513.

This is the second send-back, so the developer reviews the task after the fix.
