+++
by = "dt-office"
at = 2026-12-27T00:21:30Z
+++

Automatic review of DT-WORKSPACE-TASK-1006, commit b6dc1ca7 (range b6dc1ca7~1..b6dc1ca7), by a fresh code-reviewer agent (project-code-review) and a fresh document-reviewer agent (spec-review-checklist, design-spec, interface-spec, doc-content-class, plain-english, write-release-notes).

Result: no MAJOR finding. Three MINOR findings and three NITs, and one open question, filed as one follow-up handoff to dt-workspace.

Code:
- `TaskCommits::waits_for_lead` counts a task only when it is unreviewed, not postponed or removed, done, reviewed by the lead, and has a commit of its own or of an awaited task. It leaves out approved tasks, tasks sent back, tasks in the review mode developer and tasks not done.
- The live false count of the lead of dt, 14 to 20 all day, came from approved tasks whose task file was updated after the approval: `awaiting_lead` compares the decision with `updated`. The new clause `state == ReviewState::Unreviewed` removes them. On the live `taskctl review show dt` of 2026-12-27 the new rule counts at most 1 task, DT-WORKSPACE-TASK-1006 itself, where the old one counted 18.
- The review keeper replaces the set together with each computed review.
- Both new component tests fail on the code before the fix and pass after it. `cargo nextest run -p taskctl-core -p workspaced` passed 1055, 1 skipped.

Documents:
- DES-0027 0.133 and DES-0028 0.110 state the same rule as the code, and the change stays within the unreleased protocol 26. The versions agree with the index files. check_design_spec.py, check_interface_spec.py, check_changelog.py and prose-lint passed.

MINOR findings: no test or text records the cause of the live count, and `awaiting_lead` keeps comparing with `updated`; DES-0027 line 839 still refers to the set of tasks with commits; MAN-0014 does not state the new rule, and DT-WORKSPACE-TASK-1004 would leave it wrong.

Reviewed up to: b6dc1ca7a7ca6c062c54839bb133bb1dca02fab2
