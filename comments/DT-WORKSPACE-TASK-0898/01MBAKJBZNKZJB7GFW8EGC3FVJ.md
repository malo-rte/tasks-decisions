+++
by = "dt-office"
at = 2027-01-02T07:07:04Z
+++

Second automatic review of DT-WORKSPACE-TASK-0898 by the lead dt-office, of the fix commit 54b2cf5e after the first send-back, with code-reviewer (with project-security-review) and document-reviewer in fresh agents. No MAJOR finding; the MAJOR finding of the send-back is fixed.

- The daemon sends `unacknowledged` only for a member that is not paused, has release work and has no task in progress, in a product with a limit (`MemberInput::releases_place` and `MemberInput::reported` in daemon/workspaced/src/work.rs). The placement of members is unchanged: both callers of `releases_place` in `assign` already required the two added conditions.
- DES-0028 (field definition at 1835, conformance case at 3434-3441, example near 3536), DES-0027 ("The released place"), DES-0025, MAN-0014 and the wsctl sentence "so it works only while no other member waits for the limit" agree with the code. No copy of the withdrawn sentence is left in docs/.
- The security review found no issue: the fix only narrows what the daemon sends.
- Tests: `cargo nextest run -p workspaced -p workspaced-proto --offline` passed 384 of 384. `cargo nextest run -p wsctl --offline` passed 584 of 622; the 38 failures are all in `component_wsctl_packages`, which cannot start `gpg` in the review container, and the fix does not touch them. With daemon/workspaced/src/work.rs of 54b2cf5e^, three of the new unit tests fail on the reported field.
- prose-lint, docs-librarian validate and check-tables passed.

Four MINOR findings and seven NITs go to a follow-up handoff, among them that DES-0025 got no new version or revision row for the change, and that no component test checks the new conformance case through the socket.

Reviewed up to: 54b2cf5e6897e5c005e84790edece0502bcbc747
