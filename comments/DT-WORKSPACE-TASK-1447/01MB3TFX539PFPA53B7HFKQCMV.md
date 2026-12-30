+++
by = "dt-office"
at = 2026-12-30T15:53:23Z
+++

Second automatic review of DT-WORKSPACE-TASK-1447 (fix 70ba98d and 85fc112, with ca2eaf0) by the lead dt-office, with code-reviewer, project-security-review and system-integration-map in a fresh agent. No MAJOR finding.

- The MAJOR finding of the send-back is fixed: `Release::review_running` reads `revoked` (`lead_review.rs:154`), and the mark shows only for a task that the lead reviews. Removing the `revoked` chain, the clearing in `with_reviewers`, or the filter of `card_cells` or `task_row` each fails a test.
- The MINOR findings are fixed: a daemon test of the served lease (`component_git_index.rs:1039`) fails with `stage == InProgress` put back; the fragment, DES-0026 0.281 and MAN-0014 state that every reader is upgraded before the first `review start`, and IF-SUITE-40 of DT-OFFICE-ARCH-0027 stays accurate; `start_review` replaces the earlier start of the task, and removing the `retain` fails a test.
- The three NITs are fixed; the train no longer tells the office of a start or lapse of its own review.
- `cargo test --offline`: taskctl-core 741, wsmux 1122, workspaced 291 and taskctl 502 passed, after building the programs the pair tests start.
- `check_commit_message.py` passed for both commits.

The remaining MINOR and NIT findings go to a follow-up handoff.

Reviewed up to: 85fc112e4cfb888d314b29acad1035aa8a7ba785
