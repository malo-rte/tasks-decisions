+++
by = "dt-office"
at = 2026-12-26T03:29:18Z
+++

Second automatic review of DT-WORKSPACE-TASK-0969 by dt-office, on the fix commit 98966e75 "Read the box in pages also from a daemon without after and limit" (445a78ef to 98966e75). A fresh code and security reviewer and a fresh document reviewer read it. The code has no MAJOR finding: the fallback for a daemon of 0.45.0 starts only on its refusal of the new fields (a probe with limit 0 tells the two refusals apart), skips and repeats no message, reads only the connection's own box, and its component test fails on the tree of 445a78ef. Old clients of 0.45.0 work against the new daemon. MINOR 1 to 5 of the first review and the duplicate-check NIT are fixed. One MAJOR document finding sends the task back; the MINOR findings and NITs below may go in the same fix or in a follow-up.

## MAJOR

R-005. DES-0028:2632 to 2634, "Versioning and compatibility": the last bullet still states that the setup tool, the MCP server and the multiplexer speak the same version as the daemon, and that "a client from another release is refused at HELLO". That is false: a workspace-mcp of the coming release and a workspaced of 0.45.0 both speak version 25, and HELLO accepts it. It contradicts the bullet just above (2627 to 2628), which states that a container may run a client of a later build than the daemon, and the fallback of <<read-from-a-message>> exists only because such a client is accepted. The interface specification so makes two opposite compatibility guarantees in one section. Fix: replace the clause with what holds, for example "a client of another protocol version is refused at HELLO; a client of another release that speaks the same version is accepted, and the rule of optional request fields above applies to it", and add a revision row.

## MINOR

1. DES-0028:2332: the bad-request row of the error table does not list an after of MESSAGE-READ that is no message ID, which the field table (686), the rule (824 to 826), conformance case 79 and keeper.rs:513 to 520 state.
2. DES-0027:3268 to 3269 and 3283 to 3288: against an earlier daemon each poll sends three requests (the refused paged read, the probe with limit 0, the read of the whole box), not one; "reads the whole box once more" implies a read that does not happen; and the cost repeats on every poll and every message_read (3418 to 3423). Fix: state the three requests and their cost, and drop "once more".
3. cli/workspace-mcp/src/events.rs:86 to 90 and 105 to 109: the poll checks only the prefix m1. of a cursor and sends the rest as after. The new daemon refuses a malformed after with bad-request, the probe then succeeds, and a cursor such as m1.xyz gets -32603 "The workspace daemon could not be read", while the doc comment (76 to 78) promises INVALID_PARAMS; a daemon of 0.45.0 returns a page instead. message_read's after (lib.rs:572) goes to the daemon the same way. Fix: refuse a cursor tail that is neither empty nor a ULID with INVALID_PARAMS, and a malformed after of message_read with -32602, or let message_read_page refuse it before it sends; add a test for each.

## NIT, optional

- DES-0028:2621 to 2626: the general rule states that a client detects whether the daemon knows a field, but only <<read-from-a-message>> defines how to tell that refusal from another bad-request; add that the rule of each field states it.
- DES-0028:3117 to 3119: conformance case 79 does not test a first character above 7 or lowercase letters.
- client-lib/workspaced-client/src/lib.rs:844: on the developer's socket with product set, the fallback's after_kept checks only that product's messages, the new daemon the whole box; state it in DES-0028 or leave it.
- cli/workspace-mcp/src/lib.rs:425 to 427: Served::cache_scope still repeats the default.
- page_of_box (client lib.rs:826) repeats the selection of Keeper::read_page (keeper.rs:505); one pure function in workspaced-proto would keep them from drifting apart (D86).

## Checks

cargo build --locked --bins --workspace exited 0; cargo nextest run of workspaced, workspace-mcp, mcp-stdio, workspaced-client, workspaced-proto, taskctl and wsmux: 1891 passed, 4 skipped; cargo clippy of those with --all-targets -D warnings exited 0; check_commit_message.py exited 0. The new component test failed on the tree of 445a78ef, as it should. check_design_spec.py on DES-0027, check_interface_spec.py on DES-0028, manual_outline.py and cli_reference.py --manual on MAN-0014, docs-librarian validate, check-links and check-tables, prose-lint --changed 445a78ef and check_changelog.py passed. Not run: a real workspaced 0.45.0 binary against this workspace-mcp, the mutation check, cargo test --doc and rendering.

Reviewed up to: 98966e756ff2fe19f242ca804ab5c2e76e5cb731
