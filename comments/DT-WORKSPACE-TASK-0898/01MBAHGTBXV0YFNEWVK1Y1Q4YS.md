+++
by = "dt-office"
at = 2027-01-02T06:31:16Z
+++

Automatic review of DT-WORKSPACE-TASK-0898 (commit 9de4fcff) by the lead dt-office, with code-reviewer (with project-security-review) and document-reviewer in fresh agents. One MAJOR finding sends the task back.

- MAJOR `docs/design/DT-WORKSPACE-DES-0028-workspace-daemon-socket/DT-WORKSPACE-DES-0028-workspace-daemon-socket.adoc:1833`: the field table defines `unacknowledged` only "for a member that releases its place of the limit ...; absent for every other member", and the code breaks that guarantee of the interface. `report_of` in `daemon/workspaced/src/server/session.rs:617-637` sets the field whenever an item has waited for `place-released-after` and `Index::may_have_started` is false, without checking that the member has a place, that the product has a limit (`assign` in `daemon/workspaced/src/work.rs:130-134` collects the reports before its early return for `limit == None`), or that the member is paused. The example at DES-0028:3531 contradicts the definition too: member-c waits and has no place, yet carries `"unacknowledged"`. `wsctl work show` (`cli/wsctl/src/work.rs:23-28`) then prints "so its place goes to a member that waits for the limit" for a member with no place and in a product with no limit; MAN-0014:11142 and DES-0025 use the same wording.
  Remedy: choose one and make the code, DES-0028, DES-0027 ("The released place"), DES-0025 and MAN-0014 agree: (a) send the field only for a member that had a place and releases it, clear it when the product has no limit, fix the example, and extend `without_a_limit_a_member_with_an_unacknowledged_item_works` (`daemon/workspaced/src/work/tests.rs:1047`) to assert that `reports` is empty; or (b) define the field as "the member has left an item unacknowledged for `place-released-after` and has no task in progress, so it comes last for a place", and reword the `wsctl` sentence for a product with no limit and for a paused member, with a test of each sentence.

The MINOR and NIT findings of both reviews go to a follow-up handoff and do not block the task.

The reviewer ran the new tests of this change (workspaced-proto, workspaced unit and component_workspaced_sessions, wsctl, the wsmux login, config and session_faults tests and the wsmux pair test): 24 passed. A run of `cargo nextest run -p workspaced -p wsctl -p wsmux --offline` had 37 failures in `component_wsctl_packages` from a missing `gpg` in the review container and one timeout under load, in code this change does not touch. Authorization holds: `WORK-SESSIONS` is developer-only, and no text of a pane reaches a report.

Reviewed up to: 9de4fcff3f7ce7311cac391eb6cc6771a61825e0
