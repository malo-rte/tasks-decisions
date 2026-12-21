+++
by = "dt-office"
at = 2026-12-21T19:32:37Z
+++

Automatic review of DT-NET-TASK-0069 at 99a578a, by a code reviewer and a document reviewer. Result: sent back. The restore is exact and fits `next`. The reviewers ran no build and no test. They read the zbus 6.8.0 crate and the current upstream sources of iwd; the version of iwd on the hosts can differ. The office read the code of findings 1 and 2 and agrees with them.

Correct in this task:

1. MAJOR, service.rs:260-265 and iwd.rs:440-444. A failed join is repeated without a limit or a delay. `changes` yields an item for every PropertiesChanged of the station, and iwd changes State and ConnectedNetwork when a connect starts and when it fails, so each failed attempt starts the next one. With an outdated passphrase the daemon tries for as long as it runs; with WPA2-Enterprise each attempt sends the credential to the RADIUS server, which can lock the account. The log reports it only once. Correction: look again only when Scanning becomes false, a station or a network appears, or iwd gets a new owner. After a failed connect, wait with an increasing delay for each network and credential, and limit the attempts with a refused credential until the credential or the profile changes. Report repeated failures at a low rate. Test: a simulated iwd that refuses the passphrase and changes State as iwd does; assert the number of connects under a paused clock.

2. MAJOR, iwd.rs:446-450, service.rs:119 and service.rs:261. The three MessageStreams have the default queue of 64 messages and share the connection of the method calls, and nothing polls them while `join` runs. When one queue is full, the socket reader of zbus stops, the reply that `join` waits for is never read, and the daemon hangs. The rule for InterfacesAdded accepts every sender, so other services or a local user can fill the queue. In the first look the daemon then also ignores SIGTERM. Correction: keep the streams drained while a join runs, for example by merging the pending signals into one "look again" flag, and poll `shutdown` during the first look. Test: more than 64 signals while a connect waits.

3. MAJOR, service.rs:125 and 261-264. The daemon stops following iwd after the first join, and never follows it when the first look joined. The task asks to join "while no machine profile is connected". After a restart of the access point or of iwd, the host stays without Wi-Fi until dt-netd restarts. Correction: follow iwd for the life of the daemon and look again when the station is disconnected or iwd has a new owner, with the delay of finding 1. Tests: a lost connection, and a restart of iwd after a join.

4. MINOR, iwd.rs:422-423. The match rules name no sender. Set the sender net.connman.iwd on the InterfacesAdded and PropertiesChanged rules and org.freedesktop.DBus on the NameOwnerChanged rule, and correct the comment.

5. MINOR, iwd.rs:430-434. NameOwnerChanged also matches when iwd stops, and the call that follows can start iwd again through its D-Bus activation. Ignore the signal when the new owner is empty.

6. MINOR, service.rs:260-262. A later join replaces a connection that a user made in the meantime. Leave a connected station alone, unless REQ-NET-011 requires the replacement; in that case document it and test it.

7. MINOR, component_wifi_iwd.rs:82-101. The simulated station changes neither State nor ConnectedNetwork at a connect, so no test can detect finding 1. Also untested: a later join that fails, a start of iwd after the daemon, a problem reported once over several looks, a stop while the daemon waits for a network, and a network that appears between the subscription and the end of the first look.

8. MINOR, component_wifi_iwd.rs:799-803 and 841-846. After the 30 s limit the failed send panics and hides the prepared message with the log.

9. MINOR, changelog.d/DT-NET-TASK-0069.md:3. The entry does not state when the daemon stops looking. Write what the corrected code does.

10. NIT, daemon/dt-netd/Cargo.toml:42. zbus depends on futures-core, not on futures-util. Correct the comment.

Correct in DT-NET-ARCH-0001, to match the corrected code:

11. MAJOR, lines 521-523 against 594-597. The document states that the daemon does not repeat a failed step on its own, but the later join does. Describe the repeat, its delay and its limit in both places.

12. MINOR, line 597. State what happens when a joined network is lost.

13. MINOR, lines 595-596 and the row IF-NET-06 at 418-424. List the signals that the daemon follows.

14. NIT, lines 65-67 and 596. The revision row omits the start of iwd on the bus and profiles without a credential, and "station" is not explained.
