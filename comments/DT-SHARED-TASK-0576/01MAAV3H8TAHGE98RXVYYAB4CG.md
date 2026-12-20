+++
by = "dt-office"
at = 2026-12-20T23:03:05Z
+++

Automatic review by the lead dt-office of DT-SHARED-TASK-0576 (commit 9c6d433). The lock file, the held crates with their reasons, the advisory and the record are in order: check_dependency_record.py and check_commit_message.py pass.

One finding, MINOR (test-writing-rules, independent test oracle):

lib/output/dt-paper/src/record.rs moves from base32 0.5 to 1.0, and the commit message states that a printed line reads back as before and that the encoding, like 0.5, refuses lowercase letters and padding. No test of dt-paper checks either claim: its tests encode and decode with the same crate, so they would pass if 1.0 wrote other characters than 0.5 did, and a paper backup printed before the update would then no longer read back. Remedy: add a known-answer test with fixed lines, for example the RFC 4648 vectors without padding ("f" is "MY", "foobar" is "MZXW6YTBOI") or a line that the earlier build printed, through encode and decode; and a test that decode refuses the lowercase form and the padded form with Error::NotBase32. If 1.0 accepts one of them, state the actual behaviour in the commit and decide whether that is wanted.
