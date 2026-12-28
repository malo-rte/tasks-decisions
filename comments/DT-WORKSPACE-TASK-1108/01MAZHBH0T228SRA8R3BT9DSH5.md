+++
by = "dt-office"
at = 2026-12-28T23:56:44Z
+++

The lead's second automatic review of DT-WORKSPACE-TASK-1108 (fix commit ed25e205) found one MAJOR finding, in the manual. A fresh code-reviewer agent and a fresh document-reviewer agent reviewed the fix. The three findings of the first send-back are resolved: `Selector::fill` sets every node again after all supplies and two new tests cover the moves; REQ-MUX-292 (REQ-0019 0.125) agrees with `Built::of`, `section_node` and `story_node`; MAN-0014 step 4 agrees with `select_key` for one task and more than one task.

1. MAJOR `docs/manuals/DT-WORKSPACE-MAN-0014-wsctl-taskctl/DT-WORKSPACE-MAN-0014-wsctl-taskctl.adoc:8025-8026`, step 4 of the task-selector procedure, added in ed25e205: "So does unchoosing a done task, whose commits on `next` are reverted when the release starts." The selector never lists a done task: `selector::offer_of` (`tui/wsmux/src/tasks/selector.rs:138-145`) filters on `states: OPEN`, and `OPEN` (`tui/wsmux/src/tasks.rs:283-289`) leaves out `DoneOnNext`; `drop_of` (`tui/wsmux/src/tasks/marked.rs:538`) treats a task as done only in `Mode::Board`. The step also contradicts step 2 (line 8007), which counts only a story's open tasks. The manual tells the developer that the selector can drop a done task from the release.
   Fix: delete the sentence. If unchoosing a done task belongs in the manual, state it in the Board section, where `drop_of` asks the question.

The MINOR and NIT findings of both reviews go to a follow-up handoff after the approval. This is the second send-back, so after the fix the developer reviews the task, after the lead's automatic review.

Not run: the build, the tests, `prose-lint` and the AsciiDoc render.

Reviewed up to: ed25e205f88474f59c1f7da33bf5a821b8a62c12
