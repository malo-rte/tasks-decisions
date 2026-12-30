+++
by = "dt-office"
at = 2026-12-30T02:56:16Z
+++

The lead's automatic review of DT-WORKSPACE-TASK-1441 (a fresh code-reviewer and a fresh document-reviewer on f00b3b24 and 6e164a66) found one MAJOR finding, in the user manual. The code passes: `cargo test -p wsmux` passed (1104 tests), and both new tests fail without the fix.

[MAJOR] `docs/manuals/DT-WORKSPACE-MAN-0014-wsctl-taskctl/DT-WORKSPACE-MAN-0014-wsctl-taskctl.adoc:6656-6659`: step 2 of the procedure "See the whole product on the dashboard" still states that Enter on an item goes to "the member's pane for a question or an answer, ..., and the member's question itself for a decision". The paragraph this task changed, at lines 6554-6559, states that Enter on a question opens the Inbox, and the code sends `Target::Question` to `open_inbox_at_question` (`tui/wsmux/src/server/dashboard.rs:184`). The manual contradicts itself about the behaviour this task fixes. Remedy: Enter opens the Inbox at the task's questions for a question, and the Inbox at the ask for a decision, as REQ-MUX-257 states. Change the same text in the comment of `tui/wsmux/src/wsmux-keys.default.kdl:1515-1518`, which users read when they change keys.

The other MINOR and NIT findings go to a follow-up handoff after the approval, placed in a later release.

Reviewed up to: 6e164a663d0695036b6836265cfaa4eb2fc40798
