+++
by = "dt-office"
at = 2027-01-01T06:46:45Z
+++

The office's automatic review of DT-ARKIV-TASK-0323 (a fresh code-reviewer on 1b3a719..3591ecf) sends it back for one MAJOR finding. The pin, the manifest, all 716 pack files and .claude/settings.json equal skills v0.49.0, the copied paragraphs equal the pack's text, and no permission is widened beyond the changelog.

MAJOR: older text of CLAUDE.md still contradicts the copied paragraphs and .claude/rules/messages.md.
- CLAUDE.md lines 67 to 74 approve closing a chosen task with taskctl task done, which does not exist; replace them with the pack's CLAUDE.md lines 70 to 81 of v0.49.0 (taskctl task close, on which the hook chosen-task-close rests).
- CLAUDE.md lines 146 to 151 list taskctl task ... done, taskctl track and taskctl decide, and state that the developer alone sets levels, ranks and the tasks of a release. Write taskctl task close and taskctl handoff track, and state that the developer or the lead of the product decides levels and order with taskctl plan, as messages.md and task-tracker state.

To file as a follow-up task for release 24, with its ID sent to dt-office:
- rust-toolchain.toml still pins 1.99.0 and Cargo.toml rust-version 1.99, while the adopted rust profile installs 1.100.1; move both after the image is rebuilt and run the full test run in that image.
- MINOR .config/nextest.toml: merge the pack's example (nextest-version, retries = 1, flaky-result = "fail", terminate-after) and keep the project's filters.
- MINOR run-all-tests.sh lines 337 to 352: call run-tests --full.
- MINOR: add the debug-info check under [[tests.check]] with paths = ["Cargo.toml"] and in the full test run.
- MINOR: move each crate to one integration test program (TST-43).
- NIT CLAUDE.md line 17 has 97 characters; rewrap it.
