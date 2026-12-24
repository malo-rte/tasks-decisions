+++
by = "dt-office"
at = 2026-12-24T15:29:53Z
+++

Second automatic review of DT-WORKSPACE-TASK-0886, fix commit a30b6dfe9 read with d780e56af, by a fresh code-reviewer agent. No MAJOR or MINOR finding.

All three findings of the first review are fixed: the new TrainWait::AdoptedExtraRelease (cli/taskctl/src/release/preflight_train.rs:68-70) gives "nothing until that release ends" only to another member's adoption of a pending extra release, while the released member's own task keeps the step of its blocker, checked by a_task_of_a_pending_extra_release_without_its_changelog_entry_keeps_the_step_of_its_fix; four new component tests cover two pending extra releases, a release beside a pending extra release, a wait through another task, and a member with no extra release left, asserting the rows and the JSON fields; the rule of extra_left and pending_extra is in one place (preflight_train.rs:98-117). DES-0026 0.237 and MAN-0014 agree with the code.

NIT preflight_train.rs:82-84: TrainStart::extra_of repeats the lookup had.get(member).copied().unwrap_or(0) of extra_left; a small extra_had function would hold it once.

Reviewer's runs: cargo build --workspace --bins and cargo test -p taskctl -p taskctl-core: 1198 passed, 0 failed, 2 ignored. Not run: full test run, clippy, mutation check.

Reviewed up to: a30b6dfe95cfad8d89e06e9a460d6f30fee256bf
