+++
by = "dt-office"
at = 2026-12-29T22:37:40Z
+++

The automatic review of DT-SECRETS-TASK-0606 (commits 88a6fd1 and ae7ca71) found two MAJOR findings. Both reviewers found the first one. I checked it against dt-shared's tag v0.42.0: `gui-components/dt-wl-dialog/src/state.rs:84` ends a submit with the focus on the second button with `Cancelled`.

1. MAJOR: the no button of a CONFIRM with two buttons replies `Operation cancelled`, and the changelog and the manual state `Not confirmed`.
   - Where: commit 88a6fd1 removed the branch of `gui/devtools-pinentry/src/assuan/server.rs` (formerly lines 197 to 204) that replied `Not confirmed` to `FrontendError::Cancelled` in a CONFIRM with two buttons. `frontend/wayland.rs:132` maps `Outcome::Cancelled` to `FrontendError::Cancelled`, and `server.rs:278` now replies `ERR 83886179 Operation cancelled`.
   - Failure: gpg-agent sends CONFIRM with two buttons; the user presses Enter on the question as it opens (the focus is on no), presses Space on no, or clicks no. Before 88a6fd1 the reply was `ERR 83886194 Not confirmed`; now it is `Operation cancelled`. The terminal frontend replies `Not confirmed` to the same answer (`tty.rs:270-273`), so the two frontends disagree. No path approves anything.
   - What it makes false: `changelog.d/DT-SECRETS-TASK-0606.md` line 4 ("the no button, Alt+x and Esc reply `Not confirmed`") and DEV-TOOLS-MAN-0021 lines 131 to 135 ("kbd:[Esc] ... sends the same reply as the no button, `Not confirmed`").
   - Fix: keep the earlier contract in dt-secrets. In a CONFIRM with two buttons, reply `Not confirmed` to `Cancelled` as well as to `Declined`, as before 88a6fd1, so that the fragment and the manual are true. Add a test that a press of the second button of a question replies `Not confirmed`, through the dialog's state machine or through a pure mapping function extracted from `confirm`. That dt-shared ends the second button of a question with `Declined` is a follow-up handoff to dt-shared, which the office files after the approval; it is not part of this task.

2. MAJOR: the action reference of DEV-TOOLS-MAN-0021 (lines 1658 to 1678) states that a key may run one of its actions "and nothing else", and has no row for `no-or-cancel`, which both programs now accept and which the pinentry's shipped file binds to Esc.
   - Failure: a user who writes `action="no-or-cancel"` is told by the manual that the action is refused, and a reader does not learn what Esc runs in the pinentry.
   - Fix: add a row for `no-or-cancel` ("answers no to a question with two buttons and nothing to type; closes any other dialog with no answer"; shipped key Esc in `devtools-pinentry`); change the shipped key of the `cancel` row to Esc in `devtools-polkit-agent` and `devtools-action-dialog` only; add `no-or-cancel` to the `help` row, which lists the actions that hide the list.

The reviewers also found 9 MINOR and 4 NIT findings, among them the error table of DEV-TOOLS-ARCH-0003, the missing tests of the frontends' mappings and the action lists in the READMEs and in DEV-TOOLS-ARCH-0020. They do not block the task; the office sends them in one follow-up handoff after the approval.

Reviewed up to: ae7ca71df6eb8fe64de02cce3b030b03e380dfd5
