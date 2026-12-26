+++
by = "dt-office"
at = 2026-12-26T02:04:51Z
+++

First automatic review of DT-WORKSPACE-TASK-0970 by dt-office, on 83088705 and f182124a (2a06987e to f182124a). A fresh code and security reviewer and a fresh document reviewer read it.

No MAJOR finding. The security checks pass: withdraw_ask withdraws only an open decide ask of the socket's own member while no yes is being written, the ID becomes a path only after it is found in the keeper's map, and the keeper's mutex orders an answer and a withdrawal. A waiter that still waits is woken and gets expired. The read again in wsmux waits daemon-retry and is no busy loop. This is the first review, so the MINOR findings send the task back.

## MINOR, code

C-1. daemon/workspaced/src/server/ask.rs:676 and 682: wait runs expire(shared) before it starts its deadline. expire runs one podman ps for each product with an open ask or a running host test, each up to podman-wait (5 s). When podman waits for a lock and two products have open asks, expire takes 10 s or more, taskctl's read times out just before the reply, taskctl ends with the generic refusal of cli/taskctl/src/asked.rs:55 instead of exit code 12, and the daemon then finds the connection closed and withdraws the ask. DES-0027 [[ask-withdrawn]] states that a command that waits out its --decision-wait leaves its ask open (software-design-rules D81). Fix: start the deadline when the handler starts, before expire; add a component test with pause_podman, a short podman-wait and a short --decision-wait that asserts exit code 12 and an ask still open.

C-2. tui/wsmux/src/server/asks.rs:607 to 612 with daemon/workspaced/src/server/ask.rs:636 to 637: the root cause of the bug remains. ASK-LIST runs known_product and expire, each with at least one podman ps of up to podman-wait (5 s), and wsmux waits only daemon-answer (5 s). While podman waits, every read again fails the same way, the decide ask stays out of the Inbox, and the task's expected result (every open decide ask appears in wsmux) is not met. Fix: make the worst-case time of ASK-LIST fit within daemon-answer (read the membership once per request, leave expire's podman calls to the expiry thread, or use the last podman listing), or give Call::Asks a reply timeout above the daemon's worst case; extend the pause_podman test with the shipped waits and assert that the Inbox lists the ask while podman is paused.

## MINOR, documents

D-1. DES-0028:1570 to 1579: the trigger is incomplete for an independent client. client_closed (daemon/workspaced/src/server/socket.rs:176 to 190) counts RDHUP, HUP, ERR and any poll error but EINTR, so a shutdown of only the write side withdraws too; and the close of any member connection whose ASK-WAIT has no reply withdraws the ask, while the other waiters get expired (for example the MCP tool ask_wait, one connection per call, cli/workspace-mcp/src/lib.rs:190 to 193 and 633 to 637). Fix: state both and what the other waiters receive; add a half-close or a second waiter to the conformance case at 3036 to 3043.

D-2. DES-0026:3038 to 3046 and 641, and changelog.d/DT-WORKSPACE-TASK-0970.md:17 to 18: the ask of a command that ended with exit code 12 stays open only while no later ASK-WAIT on it is cut off; a session restarted during an MCP ask_wait withdraws it, and the MCP server does not check the action for ask_wait. DES-0026 also states without a condition that a command stopped while it waits leaves no open ask, but a stop between ASK-MAKE and the first ASK-WAIT, or between two ASK-WAIT requests, leaves it open (DES-0028:1574 to 1576). Fix: qualify both statements, and state in DES-0027:3272 to 3275 that a cut-off ask_wait withdraws a decide ask.

D-3. TM-0001:3318 to 3345 (THR-019) lacks: the closes a session did not mean (a half-close, a restart during an MCP ask_wait, a member that leaves the catalog, shared.left(role)); the cost that DES-0027:3550 to 3552 records (the decision of an interrupted command is lost while the developer could still say yes); a reassessed residual risk at 3341; and a decision line for the owner's choice of 2026-12-26 in place of "chosen by the owner on 2026-10-28" at 3343. Fix: add them.

D-4. DES-0027:2207 to 2235 and 3700 to 3708 state no failure path: when asks/ID.expired cannot be written, withdraw_ask returns the error, the ask stays open (requests/ask.rs:732 to 733, 751), and the handler logs and sends no event (server/ask.rs:752 to 757), so the ask again counts against open-asks with no waiter. Fix: state the path in "An ask" and in the verification considerations; consider a retry or a test of it.

## NIT, optional

- tui/wsmux/src/server/asks.rs:76 to 79 and read_again.rs:1 to 4: a read again follows every Err, also a permanent refusal; correct the comments or retry only Code::Failed.
- asks.rs:609: no test of daemon.up == Some(true); add the case of a failed ASK-LIST with reached: false (TST-38).
- DES-0029:7689 to 7692 restates the daemon's ASK-LIST work without a reference to DES-0027 (CC-1).
- REQ-0019:2363 and 2604: give the location of the two new tests, and add the developer's decision of 2026-12-26 as a source of REQ-MUX-087.
- REQ-0019:1587 to 1589 and asks.rs:800 to 803: a withdrawn ask is shown as "expired before you answered it"; consider naming the withdrawal.
- requests/ask.rs:727 and server/ask.rs:732 cite DES-0027 "A decision asked for"; the rule is in "An ask" (<<ask-withdrawn>>).
- An open question, not a finding: an ask made with ask_no_wait and then waited on with the MCP ask_wait is withdrawn when the call is cancelled, although DES-0027 states that an ask made without waiting stays open. State which is meant.

## Checks

cargo build --locked --bins --workspace exited 0; cargo nextest run --locked -p workspaced -p wsmux: 1243 passed, 3 skipped; cargo clippy -p workspaced -p wsmux --all-targets -D warnings exited 0; check_commit_message.py exited 0 for both messages. check_design_spec.py, check_interface_spec.py, check_requirements.py, check_threat_model.py, docs-librarian validate, check-links and check-tables, prose-lint --changed 2a06987e and check_changelog.py passed. Not run: the full test run (the member reports 67 checks passed), the mutation check, the pair tests of other crates and rendering.

Reviewed up to: f182124a0627864ebc80e54c559fd195298199ce
