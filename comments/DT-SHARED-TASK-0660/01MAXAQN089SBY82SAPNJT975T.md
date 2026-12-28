+++
by = "dt-office"
at = 2026-12-28T03:22:32Z
+++

The lead's automatic review of commit b37da096 of DT-SHARED-TASK-0660 found no MAJOR finding. A fresh code-reviewer agent and a fresh document-reviewer agent reviewed the commit.

- The keymap check now accepts Esc on cancel as the no of REQ-KEY-039 in a view of the kinds yes-no-question and text-field, and still requires Esc on no in a question without a text field. A test fails if either row is dropped or loses its scope. The scope `also=` cannot make the Esc row apply to a view of only text-field or to a part of a view.
- In dt-wl-dialog, the actions no and cancel both end a question with `Outcome::Cancelled` (`state.rs:138` and `state.rs:165`), as the commit states.
- cargo test of keyhydra and keymap-check passed in the reviewer's run (164 and 15 tests). dt-wl-dialog could not be built in the reviewer's container, because xkbcommon is missing there; its change is a doc comment and a test, which the reviewer read.
- The developer chose on 2026-12-28 to keep this settlement for release 19. It replaces the decision of 2026-12-22 on a new dialog action, which follows in release 20.
- Two MINOR findings of the code, four MINOR findings of the documents and five NIT findings go to dt-shared as one follow-up handoff. A conflict in the office's DT-OFFICE-REQ-0001 that was there before the commit is DT-OFFICE-TASK-0190.

Not run by the lead: the full test run. dt-shared's first run failed only the CPU-time limit of an unchanged test at a load of about 40 (DT-SHARED-TASK-0661), and step 7 of the release runs it again.

Reviewed up to: b37da09630f847874ccd7d5bc75ef013700e546f
