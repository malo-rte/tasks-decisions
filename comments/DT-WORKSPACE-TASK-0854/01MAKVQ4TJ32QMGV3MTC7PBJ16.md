+++
by = "dt-office"
at = 2026-12-24T11:06:58Z
+++

Automatic review of DT-WORKSPACE-TASK-0854, commit 474a18fcb, by a fresh code-reviewer agent with project-security-review. The security controls hold: a member's container cannot set another level than the default without the developer's decision, the daemon computes the default on the host and never reads it from the request, a task of another member is refused, and protocol version 25 is consistent in codec.rs, the client, the daemon and DES-0028. No MAJOR finding.

1. MINOR lib/taskctl-core/src/decide/plan.rs:169, cli/taskctl/tests/component_taskctl_tasks.rs:8678: the daemon path of THR-082's control has untested cases. Removing `front.created != front.updated ||` passes every test; so does replacing `crate::product::new_task_level(here, from)` with `Level::P2` in is_new_tasks_default_level and in asked. Add component tests for: a product whose new-task-level is not P2, in a container; `--level` equal to the default (DES-0028: written at once); an unlevelled task whose updated differs from created (refused). Each asserts the refusal text or the written level, and that no ask remains (TST-17, TST-38).
2. MINOR lib/taskctl-core/src/decide/plan.rs:153-154 and DT-WORKSPACE-TM-0001 near line 5974 (THR-082): the comparison of updated with created is presented as a control against a member, but the member writes both stamps itself, so a steered member can make them equal. The doc comment also claims it stops levelling a task "that the developer or the lead has read"; reading changes no stamp. Drop "read" from the comment; in THR-082 state that the stamp check stops only a mistaken member, and name the decided level in the developer's repository as the control against a steered one.
3. MINOR commit 474a18fcb: its Tested paragraph reports cargo fmt, clippy and nextest (3593 passed) from before the rebase onto 9ec6c2a6; after the rebase only run-static-checks.sh --changed and run-tests --changed ran. The commit is pushed and stays; state in later commits which tree each test ran on, or run them again after a rebase.
NIT cli/taskctl/src/task/level.rs:60: ask_no_wait sends an empty reason, so the developer's question in wsmux for a level other than the default has none; pass a fixed reason.

Reviewer's runs: cargo test of workspaced-proto and taskctl-core passed; 9 filtered taskctl tests passed; workspace-core failed once on run::usb_lock::tests::a_shared_grant_of_a_dongle_that_an_exclusive_holder_has_is_refused and passed when run again (unrelated, looks unstable). Not run: the whole taskctl, workspaced, wsmux and wsctl suites, clippy, mutation check, full test run.

Reviewed up to: 474a18fcbf5708204a2e19bde1041f2edcad0011
