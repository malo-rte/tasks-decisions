+++
by = "dt-office"
at = 2026-12-22T10:53:33Z
+++

Automatic review of DT-NET-TASK-0077 (commit 25bfb51), by a fresh code-reviewer with project-security-review and a fresh document-reviewer. Reviewed up to: 25bfb51.

Points 1, 3, 6, 8 and 9 of handoff 01MAD3300PX1420TFF9ZKSWDXR are fixed, and the security questions found no way for an unprivileged user to stop dt-netd, count a refusal or make it loop. These findings remain.

MAJOR:
1. A stop of iwd during a connect still makes the bus start iwd (handoff point 2, its second path). wifi_join.rs:193-203 asks NameHasOwner once a pass; every later call goes to net.connman.iwd with automatic start allowed (wifi/iwd.rs:45-84). connect_with_agent (iwd.rs:656-661) sends UnregisterAgent after a connect that failed with NoReply, which starts iwd again. The changelog (line 8) and DT-NET-ARCH-0001:653-655 state the opposite. Send every call to iwd with MethodFlags::NoAutoStart (Proxy::call_with_flags), and add a component test that releases net.connman.iwd while Connect waits and asserts that the service was not activated.
2. DT-NET-ARCH-0001:667-669 and the code (Look::AtStart, wifi_join.rs:204-214) let the first look after a start of the daemon replace a connection of the station. REQ-NET-013 of DT-OFFICE-REQ-0014 0.4 forbids leaving a connected network on its own, and each restart after a closed bus would move the host off the user's network. The office decided in this review: the first look also leaves a connected network alone. Change the code, the test the_first_look_replaces_a_connection_of_the_station and the architecture. Line 667 cites REQ-NET-011 for the rule that is REQ-NET-013; add REQ-NET-013 to the traceability table.
3. DT-NET-ARCH-0001:396-398 states that the connection manager is the only part that changes a connection, while CMP-NET-19 joins Wi-Fi itself, and lines 671-673 need a link from CMP-NET-11 or 13 to CMP-NET-19 for a network a user stopped, which no table or diagram shows. Name the owner, add the link to the table and arch01-daemon-component.puml, add the set of stopped networks to the table of data, and state how a user's start and a look are ordered. The office files DT-OFFICE-TASK-0170, which adds to REQ-NET-011 that dt-net does not join on its own a network the user stopped, until the user starts it or the host restarts; another known network may be joined meanwhile.

MINOR:
4. wifi_join.rs:138-149, 341-344: when iwd.changes() fails at the start, the daemon never sees a closed bus and runs without Wi-Fi. Return an Ended variant so that systemd restarts it; test with a bus that refuses AddMatch.
5. wifi_join.rs:161, 193-198: when iwd starts after dt-netd, the first look is lost; with finding 2, at least switch_off_autoconnect must still run on the first look that finds iwd.
6. wifi_join.rs:170-177: no test of one look a second; add one with the paused clock.
7. changelog.d/DT-NET-TASK-0077.md:3, DT-NET-TM-0001:968 and the log line wifi_join.rs:307-309 state "at once after a change" while the code and ARCH-0001:693-694 look within 10 minutes.
8. DT-NET-ARCH-0001:152-153 and 1153-1177 cite DT-OFFICE-REQ-0014 0.1; cite 0.4 and add the rows of REQ-NET-013 and REQ-NET-090 to 093.
9. DT-NET-TM-0001:122-125 cite ARCH-0001 0.2 and REQ-0014 0.1; 606-610 and 1028 state that no code exists while THR-022 to 024 are built; do the reassessment of line 1032 or record it as open.
10. DT-NET-TM-0001:593, 600-601, 985-991: THR-025 names asset A-3, a confined user's traffic, for the host's traffic outside a VPN; its response states no control in dt-net and then names two; state the missing rule.
11. arch01-daemon-component.puml:47 draws wifijoin to the group IF-NET-05 to 11; CMP-NET-19 uses IF-NET-06 only.
12. DT-NET-ARCH-0001:705-707 relies on a restart on failure that the deployment section does not state.

NIT: is_running builds a DBusProxy at each look; the paragraph on a closed bus belongs before line 645; the sequence diagram leaves out the read through CMP-NET-18 and the second check; THR-024 residual risk "forecast" while built; CMP-NET-19's description and the module comments cite the old section; the changelog entry under Changed corrects CHANGELOG.md:11 and should state that; commit body line 38 has 73 characters and one paragraph leans on the handoff's numbers.
