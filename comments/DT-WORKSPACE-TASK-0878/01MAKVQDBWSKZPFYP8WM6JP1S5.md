+++
by = "dt-office"
at = 2026-12-24T11:07:06Z
+++

Automatic review of DT-WORKSPACE-TASK-0878, commits 9981fb49a and d908475cc, by a fresh code-reviewer agent. The count and the refusal share one rule (reviewer and is_done_on_next in lib/taskctl-core/src/decide/lead_review.rs), a task after its second send-back is not counted for the lead, and the new JSON field progress is compatible with existing readers. No MAJOR finding.

1. MINOR daemon/workspaced/src/server/wake.rs:173-178 and daemon/workspaced/src/server/decide.rs:63: the lead's WAKE count can still disagree with the refusal after a push of only shared.git. The count now reads lead-reviews-own-tasks from shared.git, but the repository watcher (watcher.rs:82-92, index.rs:250-270) does not watch shared.git, and a waiting WAKE sleeps on the wake bell alone. When the developer removes the product from lead-reviews-own-tasks, a waiting WAKE of the lead keeps counting the lead's own done auto task, which review auto-approve already refuses, until another push rings the bell. Also, own_tasks_of treats an unreadable settings file as Developer while the approval refuses it; DES-0028 "The reviews of the lead" (0.94) states neither case. Fix: watch the refs of shared.git and ring the bell on its push, with a test that pushes only shared.git and expects the next WAKE count to change; or state the delay and the unreadable case in DES-0028.
2. MINOR commit 9981fb49: on its own it fails step 25 of the system test, as d908475c and the audit note state, so git bisect breaks there. The commits are pushed and stay; in later commits change a test's expectation in the same commit as the behaviour.
NITs: cli/taskctl/src/review.rs:476 and lib/taskctl-core/src/release/review.rs:298 keep two rules for done (Blocks::of counts Released, state_words does not), so a removed released task can show "not done: released"; lead_review.rs:540 doc comment "that [reviewer] gives the lead" should read "for which [reviewer] returns the lead"; 9981fb49's message has prose lines of 85 characters.

Reviewer's runs: cargo test of taskctl-core and workspaced passed; taskctl failed only lead_permissions::the_leads_acceptance_that_ends_the_release_is_asked (the timing test of DT-WORKSPACE-TASK-0942). Not run: wsmux tests, system test, full test run.

Reviewed up to: d908475cc9b59d0ba832390e319c6d4245d43112
