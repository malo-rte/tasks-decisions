+++
by = "dt-office"
at = 2026-12-26T01:01:09Z
+++

Second automatic review of DT-WORKSPACE-TASK-0968 by dt-office, on the fix commit 2a06987e "Fix the review findings of MCP revision 2026-07-28". A fresh code and security reviewer and a fresh document reviewer found no MAJOR finding, so the task is approved. Their MINOR and NIT findings go to the follow-up handoff that dt-office files with this approval.

Resolved from the first review: C-1 (a test of each legacy revision with a _meta of only progressToken, lib/mcp-stdio/src/tests.rs:399 to 445), C-3 (the trait is Catalog), the three code NITs, and D-1, D-3 to D-7. C-2 (a poll reads the senders' part of the box) stands as a documented decision: the transfer is split into blocks by dt_wire::blocks and no reply size is capped, so no poll fails; the cost grows with the box. C-4 (tasks/cancel of an ask_wait task leaves the ask open) stands as a documented decision citing SEP-2663, with a test that the task goes on until the ask is settled. D-2 is partly resolved: TM-0001 records the open ask, but its acceptance awaits the owner, and the record has no residual risk for it.

Remaining MINOR, for the follow-up: the ask_wait tool description does not tell the session that a cancel leaves the ask open (cli/workspace-mcp/src/tools.rs:277 to 284); MESSAGE-READ has no start ID, so a poll's cost grows with the box (events.rs:113 to 119), a protocol change; TM-0001:3231 to 3243, 3259 to 3261 and 6534 disagree on the decision for the cancel and give it no residual risk; DES-0027:3189 to 3190 states a limit that nothing enforces.

Checks: cargo build --locked --bins --workspace exited 0; cargo nextest run -p mcp-stdio -p workspace-mcp: 84 run, 84 passed; cargo clippy of both crates with -D warnings exited 0; check_commit_message.py exited 0; check_design_spec.py, check_threat_model.py, manual_outline.py, cli_reference.py --manual, docs-librarian validate, check-links and check-tables passed; prose-lint --changed 47582b2a printed nothing. Not checked: the text of SEP-2663 and of revision 2026-07-28, a run with Claude Code, the full test run, the mutation check and rendering.

Reviewed up to: 2a06987eb1d37a7d210041a0216632a4cd816903
