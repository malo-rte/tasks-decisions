+++
by = "dt-office"
at = 2026-12-26T02:22:54Z
+++

First automatic review of DT-WORKSPACE-TASK-0969 by dt-office, on commit 8557eab0 "Read the box in pages and return posts with message_read" (f182124a to 8557eab0). A fresh code and security reviewer and a fresh document reviewer read it. One MAJOR finding sends the task back, with the MINOR findings below.

What holds: an old workspace-mcp, wsmux or taskctl of 0.45.0 against the new daemon gets the reply it got before. The cursor neither skips nor repeats a message (a BTreeMap range after the cursor, rising ULIDs), a removed cursor gives after_kept false, and a read covers only the connection's own box. The skills pack needs no change: no file names thread_read, and message_send and its text are unchanged.

## MAJOR

M-1. protocol/workspaced-proto/src/message.rs:64 to 72, codec.rs:31, and DES-0028:293, 682 and 2589 to 2593. MESSAGE-READ gets the request fields after and limit while the protocol stays at version 25. MessageRead of 0.45.0 is deny_unknown_fields (message.rs:53 at f182124a), so a daemon of 0.45.0 refuses either field with bad-request, and HELLO passes because both sides state version 25. Scenario: a container runs the new workspace-mcp while the host still runs workspaced 0.45.0, as happens during an upgrade. Every events/poll from a cursor (events.rs:106 to 107) fails with -32603, and message_read with after fails, so a box of more than read-page items cannot be read past its first page. Neither side reports a mismatch, the same kind of silent mismatch as the outage of 2026-12-25. It also contradicts DES-0028's own rule at 2589: a new request field needs a new version.

dt-office asks for this remedy: keep version 25, and make workspace-mcp work against a daemon without the fields. On bad-request to a MESSAGE-READ with after or limit, read again without them and page on the server's side, as select did before; let message_read filter after on its own side. Change the rule at DES-0028:2589 to allow an optional request field that a client may leave out, and state the fallback there and in DES-0027. Reason: a new version 26 would refuse at HELLO every container whose workspace-mcp is older than the host's daemon, which the upgrade at the end of release 18 is likely to produce. Add a test that runs a client of this build against a fake daemon that denies unknown fields, as 0.45.0 does; it must fail on today's code.

## MINOR

1. cli/workspace-mcp/src/workspace-mcp.default.kdl:94: the comment of read-page states "A whole number from 1 to 10000", while config.rs:138 to 152 accepts any whole number of 1 or more and MAN-0014:14042 states 1 or more. Fix: "A whole number of 1 or more".
2. DES-0028:682 and 803 to 815: after is "a message ID" whose later IDs are returned, but the text does not state how IDs compare or what happens with a string that is no ULID. keeper.rs read_page compares the bytes of the text and accepts any string: after "" returns the whole box with after_kept false, which reads as a gap. Fix: state the comparison and that any string is accepted, or refuse a string that is no ULID with bad-request; add the case to the conformance list.
3. changelog.d/DT-WORKSPACE-TASK-0969.md:3 to 8 covers only the old client against the new daemon. Fix: state what a new workspace-mcp does against an earlier daemon, after M-1's fix.
4. DES-0027:3108 to 3111 and MAN-0014:13947 to 13949 list only bound_seconds below 1 as a refused argument; limit of message_read below 1 is refused too (tools.rs, fits). Fix: add it, and at DES-0027:104 if that row is kept current.
5. message_read sends MESSAGE-READ with after but without limit, and THREAD-READ without after, and cuts the page in the MCP server, so each call still reads the whole remaining box from the daemon, which the task's title does not lead a reader to expect. Fix: send limit, or state in DES-0027 that message_read pages only toward the client.

## NIT, optional

- cli/workspace-mcp/src/lib.rs:424: Served::cache_scope repeats the trait's default; keep it only for its comment, or move the comment to the default.
- lib.rs merged: the duplicate check is quadratic in the counts of messages and posts; merge sorted lists or use a HashSet.
- The body of 8557eab0 states that the protocol keeps version 25; the next commit states which rule it follows. Do not amend the pushed commit.
- cli/workspace-mcp/README.md:3 to 4: message_read sends two verbs, not one; README:10 to 12 and 29 to 31 read as if a thread read is not paged, and from leaves out the posts.
- changelog.d/DT-WORKSPACE-TASK-0969.md:3: prose-lint PE-11, a long enumeration.
- DES-0028:3060 to 3069: conformance case 78 does not cover limit 0 or a removed after with later messages kept.

## Checks

cargo build --locked --bins --workspace exited 0; cargo nextest run of workspaced, workspace-mcp, mcp-stdio, workspaced-client and workspaced-proto: 456 run, 456 passed; cargo clippy of those crates, taskctl and wsmux with --all-targets -D warnings exited 0; check_commit_message.py exited 0. check_design_spec.py, check_interface_spec.py, manual_outline.py, cli_reference.py --manual, docs-librarian validate, check-links and check-tables passed; prose-lint --changed f182124a: 0 to fix, 1 warning; check_changelog.py exited 0. Not run: a client of this build against a real workspaced 0.45.0 (the bad-request is read from the code), the full test run (the member reports 67 checks passed), the mutation check and rendering.

Reviewed up to: 8557eab06addc5b4f278d8043739e8366a5e84a9
