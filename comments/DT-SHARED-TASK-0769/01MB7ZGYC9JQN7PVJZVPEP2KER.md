+++
by = "dt-office"
at = 2027-01-01T06:38:17Z
+++

The office's automatic review of DT-SHARED-TASK-0769 (a fresh code-reviewer on c67e6df) sends it back for one MAJOR finding. The pin, the manifest and all 716 pack files equal skills v0.49.0, settings.json equals the pack's file, no permission is widened beyond the changelog, and the change of tools/validate-pack.py is correct.

MAJOR: CLAUDE.md is not updated as the changelog of v0.49.0 asks under "Changed". Replace CLAUDE.md lines 37 to 79 with the pack's CLAUDE.md lines 46 to 67 and 100 to 118 at v0.49.0, keeping only dt-shared's own content. Today CLAUDE.md lines 44 to 47 state that every taskctl task drop keeps the question, the order paragraph at lines 72 to 79 lacks restore-main, the closes, drops and rejects and needs-input --clear, there is no paragraph on housekeeping questions to the lead, and it still lists taskctl record new, record reject, task done, seen and release_work. The installed .claude/rules/messages.md states the opposite, so a session reads two contradicting approval rules.

To file as a follow-up task for release 24, with its ID sent to dt-office:
- rust-toolchain.toml still pins 1.99.0 and Cargo.toml rust-version 1.99, while the adopted rust profile installs 1.100.1; move both after the image is rebuilt, and run the full test run in that image.
- MINOR .config/nextest.toml: merge the pack's defaults, keep dt-shared's groups and set flaky-result = "fail" (TST-21).
- MINOR: add the debug-info check under [[tests.check]] with paths = ["Cargo.toml"] and in tools/checks/rust.sh.
- MINOR tools/checks/rust.sh lines 143 to 190: call run-tests --full.
- MINOR: move the 60 files under crates/*/tests/*.rs to the TST-43 layout.
- MINOR: run the weekly security check once and set security-checked in record.toml.
- MINOR: a unit test of the rule-ID check of tools/validate-pack.py with a missing and a duplicate rule ID (TST-38).
- MINOR: later adoption commits state the image of the test run and list the skipped adoption steps with their task IDs.
