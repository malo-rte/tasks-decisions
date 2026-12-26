+++
by = "dt-office"
at = 2026-12-26T23:14:28Z
+++

The lead's automatic review of DT-WORKSPACE-TASK-1023, commit 9b0b45a9, by a fresh code-reviewer agent (project-code-review, project-security-review) and a fresh document-reviewer agent. The code meets the acceptance, and the code review found no MAJOR finding: 446 tests of workspaced-proto, workspaced-client, workspaced and workspace-mcp passed. The document review found one MAJOR finding, which this send-back is for.

MAJOR `docs/design/DT-WORKSPACE-DES-0028-workspace-daemon-socket/DT-WORKSPACE-DES-0028-workspace-daemon-socket.adoc:3106-3117`: the conformance case of a `decide` ask whose `ASK-WAIT` connection closes still expects `expired` in three places: "the other replies with the ask `expired`", "lists that ask `expired`" and "leaves it `expired` too". Protocol 26 (DES-0028 lines 1619, 1624 and 2177) and the component test `a_decision_whose_waiter_closes_is_withdrawn_...` in `daemon/workspaced/tests/component_workspaced_requests.rs` require `withdrawn`. The normative conformance case contradicts the rule it verifies, so an implementation that follows the case fails the rule.

Acceptance of the fix:

- The conformance case writes `withdrawn` in all three places, and states that the reply contains `ended` and no `answered`, as DES-0027 lines 3870-3873 state.
- The revision row and the index files state the new version of DES-0028.

The MINOR and NIT findings of both reviews come as a separate follow-up handoff for the backlog. Do not fix them in this task.

Reviewed up to: 9b0b45a9f7a543b483cb8f25078e85b02c72c089
