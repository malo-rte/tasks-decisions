+++
by = "dt-office"
at = 2026-12-26T03:00:40Z
+++

Second automatic review of DT-WORKSPACE-TASK-0970 by dt-office, on the fix commit 445a78ef "List and wait for asks with no podman ps, and fix review findings" (8557eab0 to 445a78ef). A fresh code and security reviewer and a fresh document reviewer read it. The code has no MAJOR and no MINOR finding: C-1, C-2 and the code NITs of the first review are fixed. D-1 to D-4 are fixed. One MAJOR document finding sends the task back; the MINOR findings and NITs below may go in the same fix or in a follow-up.

## MAJOR

R-001. DES-0027:2263 to 2268, TM-0001:3333 to 3336 and the TM revision row at line 360 state that the decide ask is withdrawn when the MCP server's ask_wait call is cancelled. workspace_mcp::serve (cli/workspace-mcp/src/lib.rs:378 to 395) reads stdin one line at a time and replies to each line before it reads the next, so while ask_wait waits in ASK-WAIT the server does not read notifications/cancelled. When it reads the cancel, the daemon has already replied, and a wait that ended with its reply withdraws nothing. DT-WORKSPACE-REP-0003, near line 198, records the same. Only a restart of the session, or the end of the MCP server, closes the connection during the wait. Consequence: the threat model records a false belief about an open approval, the risk THR-016 describes: a session believes it withdrew an ask while the developer's yes still acts on it. Fix: remove the cancel in the three places, keep the restart of the session and the end of the MCP server, and state that a cancel of a waiting ask_wait is read only after the wait ends and withdraws nothing, as THR-016 states for a task.

## MINOR

1. changelog.d/DT-WORKSPACE-TASK-0970.md:13 to 17: "where before it could end with a refusal and its ask was withdrawn" describes f182124a of this same task, which no tag contains. For a reader of the release, the command before failed with no reply within --decision-wait and the ask stayed open. Fix: state what v0.45.0 did, or drop the clause.
2. DES-0027:2243 to 2250 and TM-0001:3342 to 3345: after a failed withdrawal "the ask ends when the developer answers it or at its expiry". In the code a later ASK-WAIT on the ask that is cut off before its reply calls withdraw_unwaited again, as DES-0027:2261 to 2263 states. Fix: add that third end in both places.

## NIT, optional

- daemon/workspaced/src/server.rs:128: the comment cites DES-0027 <<ask-expires>>, an anchor that does not exist; cite the section "An ask" or "The requests".
- TM-0001:3376: the decision line quotes "Withdraw on close"; quote the name DES-0027 uses, "Withdraw a decision's ask when its waiter closes".
- tui/wsmux/src/server/asks.rs:801: "expired before you answered it" also for a withdrawn ask (kept from the first review; the member explained that a distinct state needs a protocol field).

## Checks

cargo build --locked --bins --workspace exited 0; cargo nextest run -p workspaced -p wsmux -p taskctl: 1708 passed, 4 skipped; cargo clippy of those crates with --all-targets -D warnings exited 0; check_commit_message.py exited 0 with 4 GC-11 warnings. check_design_spec.py on DES-0026, DES-0027 and DES-0029, check_interface_spec.py on DES-0028, check_requirements.py on REQ-0019, check_threat_model.py on TM-0001, docs-librarian validate, render --check, check-links and check-tables, prose-lint --changed 8557eab0 and check_changelog.py all passed. Not run: the mutation check, the new tests against the old daemon, and rendering.

Reviewed up to: 445a78ef8b3e96a1d703dc706e4b4ab7428e6a35
