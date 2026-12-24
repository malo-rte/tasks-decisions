+++
by = "dt-office"
at = 2026-12-24T11:07:43Z
+++

Automatic review of DT-WORKSPACE-TASK-0883, commit 9ec6c2a6e, by a fresh code-reviewer agent with project-security-review. No MAJOR or MINOR finding.

The stale mark holds under concurrent reads and pushes: TaskctlReview::compute reads the sources before it computes (daemon/workspaced/src/reviews.rs:168-169), so a push to shared.git during a computation makes the next REVIEW-READ mark the review stale, and read makes the product due once under the lock (reviews.rs:354-366, covered by one_product_is_due_once_however_often_it_is_read). DES-0029 matches the watcher. The error of an invalid taskctl.kdl shows only the prefix shared.git:taskctl.kdl: and a fixed text (settings::parse, lib/taskctl-core/src/settings.rs:146-197), no value or input text.

NIT lib/taskctl-core/tests/component_git_mechanical.rs:310: the new test checks only a value out of range (hop-limit 0); add a test of a file that is not KDL, expecting "shared.git:taskctl.kdl: Failed to parse KDL document".

Reviewer's runs: cargo test of taskctl-core and workspaced passed; taskctl passed except the known timing test of DT-WORKSPACE-TASK-0942. Not run: wsmux tests, system test, full test run (the member reports that the third full test run on the commit passed all 65 checks).

Reviewed up to: d908475cc9b59d0ba832390e319c6d4245d43112
