+++
by = "dt-office"
at = 2027-01-01T06:28:42Z
+++

The office's automatic review of DT-LAB-TASK-0085 (a fresh code-reviewer on 75aa037..7b296d0) sends it back for one MAJOR finding. The pin, the manifest and all 716 pack files equal skills v0.49.0, and no permission is widened beyond the changelog.

MAJOR: CLAUDE.md is not updated as the changelog of v0.49.0 asks under "Changed". Copy the paragraphs of the pack's CLAUDE.md at lines 46 to 67 and 100 to 118 of v0.49.0 into dt-lab's CLAUDE.md, with the current command names. dt-lab's CLAUDE.md lines 41 to 49 still list taskctl task done, record, outside, ask and seen, state that every taskctl task drop keeps the question, and have no paragraph on an order of the lead. The installed .claude/rules/messages.md states the opposite, so a session reads two approval rules for the same command, and the hook chosen-task-close rests on a close that CLAUDE.md approves.

Smaller findings, to fix in the same commit or in a follow-up task:
- MINOR: copy test-writing-rules/examples/nextest.toml to .config/nextest.toml (TST-40), so that a flaky test fails its run.
- MINOR: run-all-tests.sh lines 38 to 43 call cargo nextest run and cargo test --doc directly; call run-tests --full as the changelog asks.
- MINOR: list rust-coding-rules/scripts/debug-info under [[tests.check]] with paths = ["Cargo.toml"] and call it in the full test run.
- NIT: run-static-checks.sh line 65 passes a host path to check-pack --skills-repo.
- NIT: the commit message states that the full test run passes without the report of the run.
