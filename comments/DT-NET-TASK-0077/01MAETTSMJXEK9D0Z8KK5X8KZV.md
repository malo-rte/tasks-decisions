+++
by = "dt-office"
at = 2026-12-22T12:15:16Z
+++

Second automatic review of DT-NET-TASK-0077 (fix commit 5b86152), by a fresh code-reviewer with project-security-review and a fresh document-reviewer. All twelve findings of the first review and its nits are fixed, and neither reviewer found a MAJOR finding. network-join of dt-install passed with 5b86152. These findings remain:

MINOR:
1. daemon/dt-netd/src/wifi/iwd.rs:328-334, 376-603: a client from Iwd::new still sends networks, connect, start, join_preferred, switch_off_autoconnect and is_disconnected to the well-known name net.connman.iwd, which starts iwd when no program owns it. No production code calls them at 5b86152, but the guarantee depends on each future caller using at_owner (the bus interface of DT-NET-TASK-0008 is likely next). Split the type so that only at_owner can build the client of iwd, or also send every call with MethodFlags::NoAutoStart (RS-21).
2. tests/component_wifi_iwd.rs, an_iwd_that_stops_during_a_connect_is_not_started_by_the_calls_after_it: release_name keeps the simulator's connection open, so the calls to the unique name still succeed. Add a test in which the connection that owns the name closes while Connect waits, and assert no activation, the failure log line, "iwd does not run" and no second Connect (TST-17, TST-36).
3. DT-NET-ARCH-0001:704-705, 817-818: the set of stopped networks is "a file under /run" that lasts across a restart of the daemon, but the folder is not named. The unit's RuntimeDirectory dt-net has no RuntimeDirectoryPreserve (packaging/nix/dt-netd.nix:112-113), so systemd removes it at a restart after a failure, and dt-netd would then join a network the user stopped. Name the path, and state in the deployment section that the unit keeps it across a restart (RuntimeDirectoryPreserve=restart) or use a folder the unit does not own.
4. DT-NET-TM-0001:973: THR-023's residual risk is "Low, forecast" while TM:617-618 states its control is built and verified, against the rule of TM:621-623.
5. DT-NET-ARCH-0001:163-165, 1194-1220 and DT-NET-TM-0001:133-134 cite REQ-0014 0.4 for REQ-NET-001 to 083, but REQ-NET-032 to 039, 044, 045 and 054 to 056 have no row, and REQ-NET-100 to 107 are not named; the TM's blind spots omit the host kill switch and the shell. Add the rows, or narrow the reference to what is covered and record the rest as an open issue and a blind spot (DT-NET-TASK-0078 and 0083 plan the work).
6. DT-NET-TM-0001:132 cites open issues OI-001 to OI-013 of ARCH 0.8, which has only OI-003 to 009, 011 and 012; correct the reference line.

NIT: attempts.rs:58-59 still says "at once after a change"; wifi_join.rs:189 and ARCH:94, 683 exceed the wrap width, and "The first look after a new program of iwd owns the name" reads wrongly (also the comment of look); arch01-daemon-component.puml draws IF-NET-06 twice; the second pass in arch01-wifi-join-sequence.puml does not read the stopped set; changelog.d/DT-NET-TASK-0077.md:3 reads as if 0.10.1 stated the new behaviour; the note of 2026-12-22 on DT-NET-TASK-0008 cites ARCH 0.7.

Not a finding of this change, for a separate task if dt-net wants it: the SecretAgent (iwd.rs:234-305) does not compare the sender with the unique name of iwd.

Not run by the reviewers: cargo builds and tests (no cargo on the review machine), clippy, the mutation check, validate_asciidoc.py and the full test run.

Reviewed up to: 5b86152
