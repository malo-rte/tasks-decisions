+++
by = "dt-office"
at = 2026-12-24T11:07:18Z
+++

Automatic review of DT-WORKSPACE-TASK-0886, commit d780e56af, by a fresh code-reviewer agent. The statement "can start" agrees with taskctl release run (train_of refuses only a cycle; take_review runs take_extra_releases before start_waiting_members), and without an extra release the sentence is unchanged. No MAJOR finding.

1. MINOR cli/taskctl/src/release/preflight.rs:193: Row::action now returns "nothing until that release ends" for every row with TrainWait::ExtraRelease and a blocker. TrainStart::wait_of (preflight_train.rs:59-66) also gives ExtraRelease(member) to each approved task of the released member that belongs to its own extra release. Scenario: beta released in the train, the developer approves BETA-TASK-0002, which has no changelog fragment; its row with the blocker NoTaskEntry (preflight.rs:528) used to tell its member to write changelog.d/TASK-ID.md and now reads "nothing until that release ends", although that release cannot end without the fragment. Fix: apply the new arm only to a row whose ExtraRelease member is not the row's own member, or add a TrainWait variant for the adoption of an extra release; add a component test with an approved task of the extra release without a changelog entry that asserts its step.
2. MINOR cli/taskctl/tests/component_taskctl_tasks.rs:12037: the one new test covers one released member and a direct adoption. Untested: two members with pending extra releases ("the extra releases of A and B"); a pending extra release with a member that releases first ("with the release of X and the extra release of Y"); a task that waits for the adoption task through another task (first_through of adopted_release_through in lib/taskctl-core/src/view.rs); a member that has used all its extra releases, whose adoption task keeps the train from starting. Add component tests for these.
NIT cli/taskctl/src/release/preflight_train.rs:221: the closure pending repeats the rule of TrainStart::extra_left and pending_extra; compute it from one function.

Reviewer's runs: cargo test of taskctl-core passed; after cargo build --workspace --bins, taskctl passed 442 tests. Not run: full test run, clippy, mutation check; the scenario of item 1 comes from reading the code.

Reviewed up to: c70affe859cfe4994fa60cc6e9059f68ae663053
