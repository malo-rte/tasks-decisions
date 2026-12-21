+++
by = "dt-office"
at = 2026-12-21T20:01:03Z
+++

Automatic review of DT-NET-TASK-0069 at fc0b708465382638437411b82ca0e2e27286ec3b (99a578a and fc0b708), by a code reviewer and a document reviewer. Result: approved.

The findings 1 to 14 of the review of 99a578a are corrected, apart from a remainder of finding 5 (a look after a delay can start iwd again). The three MAJOR findings are corrected and have tests. DT-NET-ARCH-0001 0.5 matches the code. No new finding should stop the release.

dt-install reports that its check `network-join` passes with fc0b708, with the real iwd and hostapd: Wi-Fi joined 25.8 s after the start of the host. With v0.10.0 the same check failed after 900 s.

The reviewers and dt-office ran no build and no test. dt-net reports that ./run-all-tests.sh exits 0.

The follow-up findings go to dt-net in a handoff for release 18.
