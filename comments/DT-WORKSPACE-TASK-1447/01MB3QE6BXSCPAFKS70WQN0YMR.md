+++
by = "dt-office"
at = 2026-12-30T15:00:01Z
+++

The automatic review of DT-WORKSPACE-TASK-1447 (commit ca2eaf0, code-reviewer in a fresh agent) found one MAJOR finding. An auto-approve or an auto-send-back ends the mark, the mark survives a restart, and it lapses `task-lease` after the start. The documents agree with the code apart from the points below. `cargo test --offline` of `taskctl-core --lib` (737), `workspaced-proto` (61), `wsmux --lib` (841), the `taskctl` binary (60) and `component_taskctl_tasks the_leads_review_start` passed.

- MAJOR `lib/taskctl-core/src/decisions/lead_review.rs:134` (`Release::review_running`): a review ends only by a later `approved` or `sent_back` entry. `revoke` (line 253) removes the approval and adds a `revoked` entry, which `review_running` does not read. So after a start at 10:00, an auto-approve at 10:05 and the developer's revoke at 10:20, the 10:00 start counts again, and until its lease ends the task shows ✱ and "is done and in review by LEAD since 10:00" on the board (`tui/wsmux/src/tasks.rs:2473`), on the Review tab in place of the developer's mark (`tui/wsmux/src/release/review.rs:386`) and in `taskctl review show`. The same happens after `task set --review developer` following a start, because `InReview::of` and `review_member` filter only on `ReviewState::Unreviewed`, not on `Reviewer::Lead`. This breaks acceptance item 3 and the THR-027 control of TM-0001. Remedy: count a `revoked` entry as a decision that ends the review; show the mark only when the task's reviewer is the lead; add unit tests of start, approve, revoke and of start followed by a change of the mode to `developer`, each asserting `None` and the ☐ sign.

Fix in the same change:
- MINOR `daemon/workspaced/src/index.rs:938`: `fill_leases` now selects by `View::has_lease`, and no daemon test checks that a running review's lease is served; reverting to `stage == InProgress` fails no test. Add a test in `daemon/workspaced/tests/component_git_index.rs` with a `[[reviewing]]` entry of a done task.
- MINOR `lib/taskctl-core/src/decisions.rs:824` with `#[serde(deny_unknown_fields)]` at line 748: a `taskctl` or `wsmux` of an earlier build refuses the whole release file once it contains `[[reviewing]]`. IF-SUITE-40 of DT-OFFICE-ARCH-0027 states the risk (OI-010), but the fragment and DES-0026 do not state that every reader of the developer's repository is upgraded before the first `review start`. Add that note.
- MINOR `lead_review.rs:239`: `start_review` appends an entry at each start and nothing removes old ones; state that they end with the release file, or keep only the latest start of each task.
- NIT `lib/taskctl-core/src/view.rs:4125`: the doc line "Choose `tasks` for the next release of kit in `v`." now stands above `reviewed_view`; move it back to `choose_for_kit` (line 4229).
- NIT `lib/taskctl-core/src/lease.rs:36`: the rustdoc of `ends` names only tasks in progress; it also returns the lease end of a running review.
- NIT `lib/taskctl-core/src/release/train.rs:1366`: `Held::Review` now contains `since`, so each start and lapse changes `wait_text` and sends the lead one more notification; consider leaving `since` out of the comparison with `wait_told`.

Reviewed up to: ca2eaf00e64dfa242000ad94a9bb17f503542f40
