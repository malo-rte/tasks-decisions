+++
by = "dt-office"
at = 2026-12-22T01:12:46Z
+++

Automatic review of DT-SECRETS-TASK-0490 (commit f3a12f8), by code-reviewer with project-security-review and document-reviewer.

MAJOR (block approval):
1. protocol/mpass-proto/src/transfer.rs:152-166 (append_cleared), called from receive_request and daemon/mpass-secretd/src/main.rs:2350: the daemon keeps a request of any size in memory, and the only stop is a failing try_reserve_exact. On Linux with the default overcommit setting that allocation rarely fails, and the daemon runs without mlockall under a systemd user service. A program of the owner can send 64 KiB blocks that never end, on up to 64 connections (MAX_CONTROL_CONNS), and grow mpass-secretd until the OOM killer or MemoryMax stops a process of the session. The client never receives the documented ERR "this receiver has no memory ...". When the doubled size cannot be reserved, each later block copies the whole buffer (cost grows with the square of the size). No test reaches the Err branch. Remedy: stop a request transfer for the storage reason the daemon already applies: no request it can serve is longer than the request line plus one blob of limits blob-bytes, so receive the request with receive_stored and that size, and state the reason in DES-0001 and MAN-0003 (D91 lets a receiver stop when it cannot store the data). Add a test that drives the stop through an injected limit or allocator and checks the ERR, and keep the fallback growth from copying the whole buffer for each block.
2. DEV-TOOLS-DES-0001 0.22: line 384-386 still states "the receiver of each transfer limits the total by its own setting", which no longer exists; lines 1151-1153 (ATTACH-ADD errors) still give "ERR the data is longer than <N> bytes, the most this receiver accepts", while the code and lines 2631, 2773 and 3330 give "... the most that is stored". Replace the clause with: a request and a reply have no largest size, and a receiver stops a transfer only for the reasons in <<blocks>>; fix the error text.

MINOR:
- DES-0001:2645 "A receiver SHALL NOT refuse data for its total size" contradicts the ATTACH-ADD refusal over limits blob-bytes; write the exception into the clause.
- DES-0001:194-199, 2624-2629, 2766-2767 and the Security section (2984-2988): state when the no-memory ERR is sent, and record the memory use by a same-user peer as a residual risk in the Security section and in ARCH-0002, or remove it with finding 1.
- DES-0001 revision 0.22 and :doc-date:, docs/_index.yaml:244, docs/INDEX.adoc:77 and DES-0033 revision 0.23 are dated 2026-12-20; the change is of 2026-12-22.
- DES-0033:407-414: "They limit what is stored, not the size of a transfer" contradicts the next sentences; write that the daemon stops an ADD whose entry passes that size.
- lib/mpass-core/src/transfer.rs:159-169 and changelog.d/DT-SECRETS-TASK-0490.md: the last release required request-bytes and reply-bytes in every replace file (CHANGELOG.md:149), and now such a file is refused, so every daemon and client fails after the upgrade. Accept the two settings for one release with a warning that names them as removed, or make the error state that they were removed and the line is to be deleted, and test the text. The changelog entry states the effect and that the user removes them before the upgrade.
- tools/nothing-to-document.py:317-332: --test-only checks only the new side of each hunk. A change that merges two test modules and removes the shipped function between them passes (reproduced). Check the removed old-side lines against the test spans of the file at the merge base, with tests.

NIT:
- tools/nothing-to-document.py:303: the blanking ends a block comment at the first */, but Rust nests block comments; a #[cfg(test)] inside a nested comment makes a shipped body a test span (reproduced).
- tools/nothing-to-document.py:333-345: a .rs file that is not UTF-8 raises a traceback; exit with one line.
- lib/mpass-core/src/mpass.default.kdl:358-360: name ATTACH-ADD; ATTACH-GET data has no limit.
- MAN-0003, limits block-bytes: each side keeps the whole request or reply in memory, not one block.
- DES-0001:193: rename the row "Maximum message size".
- DES-0033:407: state the reason instead of citing software-design-rules D91 (doc-content-class CC-6).
- The commit's body claims a receiver stops only when it has no memory for the next block; correct it in the next commit.

A pre-existing issue outside this change, to file separately: serve_connection sets no read deadline before receive_request, so 64 clients that never finish a request take every control connection, LOCK included.

Not run: no cargo build or test, and no daemon; the OOM scenario is inferred from the code and Linux overcommit behaviour.
Reviewed up to: f3a12f8d355a0badb2fec81311d04a5b8d1e28a8
