+++
by = "dt-office"
at = 2026-12-25T23:27:35Z
+++

First automatic review of DT-WORKSPACE-TASK-0968 by dt-office, on commit 47582b2a (6c1c000a to 47582b2a). A fresh code and security reviewer and a fresh document reviewer read it.

No MAJOR finding. Older clients still work: every request without the modern _meta key takes the legacy path, checked in the code and with the built binary. resources/read serves only the built-in texts by exact URI, so no path reaches a file. A poll reads only the socket's member's box, and a task is read through ASK-READ on the member's socket. The daemon's protocol is unchanged. Every security claim of THR-016 holds in the code.

This is the first review, so the MINOR findings send the task back. Fix each MINOR finding; the NITs are optional.

## MINOR, code

C-1. lib/mcp-stdio/src/tests.rs:366. No test sends a legacy request whose params._meta has other keys, such as {"progressToken": 5}, which a client of 2025 sends with tools/call. era() (lib.rs:242 to 268) chooses the modern era by the one key io.modelcontextprotocol/protocolVersion; a later change to "any _meta" would refuse every current session's tool calls with -32602, and no test would fail. Fix: for each version of LEGACY_VERSIONS, a codec test of tools/list, tools/call and ping with a _meta of only progressToken, asserting the exact legacy result with no resultType.

C-2. cli/workspace-mcp/src/events.rs:113 to 119. Each events/poll sends one MESSAGE-READ with include_read: true, so the daemon returns the whole box with full texts, and the server then keeps at most events-per-poll events. With event-poll at 30 s, each poll costs time and memory in proportion to the whole box (software-design-rules D91, the suite's chunk rule). Fix: a MESSAGE-READ with a start ID, a count and a form without texts, or record the cost and its limit in DT-WORKSPACE-TASK-0969 and fix it there.

C-3. lib/mcp-stdio/src/lib.rs:156. The trait Tools now also supplies prompts, skills, event types, polls and tasks, so its name misleads (software-design-rules D67 to D80). Fix: rename it for what the server offers, such as Catalog, with its implementation Served in cli/workspace-mcp/src/lib.rs.

C-4. lib/mcp-stdio/src/tasks.rs:88 to 93 and 386 to 391. tasks/cancel returns {} and changes nothing: tasks/get still reports working, and the ask stays open, so the developer can still say yes and a packages build, a host test or a stop of another member runs after the session believes it withdrew. The comment claims the extension allows this, without a citation. Fix: cite the clause of the tasks extension of 2026-07-28 that allows it, or refuse the cancel with the extension's error code, or withdraw the ask; add a test of tasks/get after a cancel; and record the decision in the threat model (D-2).

## MINOR, documents

D-1. TM-0001 lines 3217 to 3227 and 6488. The analysis (each boundary TB-1 to TB-5 walked) has no entry for the new entry points events/poll, skills/*, resources/read, tasks/* and the choice of era per request. Fix: add the entry, state that the choice of era grants no access and bypasses no check, and why no new threat follows.

D-2. TM-0001 lines 3225 to 3227 and DES-0027 lines 3207 to 3209. The threat model does not state that tasks/cancel of an ask_wait task leaves the ask open. Fix: record it under THR-016 or as a threat, with its decision, consistent with C-4.

D-3. TM-0001 lines 3217 to 3219 lists the event's fields as "ID, sender, product and time", while DES-0027 (3194 to 3196) and the code (events.rs:211 to 218) also have fromProduct and thread (doc-content-class CC-1). Fix: refer to DES-0027 mcp-event and keep only the security property that the event contains no text a sender wrote.

D-4. DES-0027 lines 3120 to 3121 and 3133: an initialize with the new _meta fits both bullets; the code serves initialize as legacy always (lib.rs:286 to 288). Fix: state that.

D-5. DES-0027 lines 3137 and 3210: "as before" twice describes the subject against an earlier implementation (CC-5). Fix: state the behaviour itself, with a cross-reference.

D-6. DES-0027 lines 3173 to 3176: "Each poll reads the whole box", while the code reads only the messages from the senders in from (events.rs:113 to 118), and a cursor holds only for the same from; a change of from reports a false gap (events.rs:166 to 174). Fix: state both, or file a code task if the cursor should survive a change of from.

D-7. MAN-0014 lines 14035 to 14037: the three new timing rows sit under "What it limits", but the server only returns hints (nextPollMs, pollIntervalMs, ttlMs) and refuses no earlier request. Fix: describe them as the pause that workspace-mcp asks a client to wait.

## NIT, optional

- lib.rs:244 to 248: a legacy tasks/get or tasks/cancel gets -32602 with a message about revision 2026-07-28; -32601 fits a legacy client better.
- events.rs:163 to 176: the string comparison of IDs relies on monotonic ULIDs (keeper.rs:313) and the BTreeMap order (keeper.rs:164); state that in the module comment.
- lib.rs:331 to 333: skills() and event_types() are built again for every modern request; compute them only for the methods that need them.
- config.rs:132 to 147: limits events-per-poll has a largest value of 10000 fixed in code; state the reason or remove it (chunk rule).
- DES-0027:3203 "no ttlMs" where the result has "ttlMs": null; DES-0027:3200 to 3202 lacks the case of a failed first ASK-READ (tasks.rs:243 to 247); DES-0027:3128 long list (PE-11); DES-0027:3161 to 3197 a poll's cursor and gap steps have no diagram; MAN-0014:14035 to 14038 keep the timing rows together.

## Checks

cargo build --locked --bins --workspace exited 0. cargo nextest run -p mcp-stdio -p workspace-mcp: 82 tests run, 82 passed, including the pair tests against the real workspaced. Lines sent to the built workspace-mcp serve: initialize of 2025-11-25, tools/list and ping with _meta.progressToken got legacy replies; server/discover listed the three extensions; resources/read of skill://workspace/inbox/../../../etc/passwd and file:///etc/passwd got -32602. check_design_spec.py, check_threat_model.py, manual_outline.py, cli_reference.py, docs-librarian validate, check-links and check-tables passed. prose-lint: 0 to fix, 1 warning. check_commit_message.py passed.

Not checked: conformance with the official text of revision 2026-07-28 and its extensions, and a run with Claude Code itself. The note should record which revision Claude Code sends and whether it uses server/discover, the event and tasks; that is the largest remaining risk after today's protocol mismatch. Also not run: the full test run, clippy, the mutation check and rendering.

Reviewed up to: 47582b2a5faf61b047c7bf31c0fa7a34531c9475
