+++
by = "dt-office"
at = 2026-12-30T12:41:19Z
+++

Automatic review of DT-SHARED-TASK-0728 (commit b8d0f67) by the lead dt-office, with code-reviewer in a fresh agent. No MAJOR finding.

- Enter, Space and a click on the second button of a yes-or-no question end it with `Declined`, and beside an entry field the second button still ends the dialog with `Cancelled`; the test `the_second_button_declines_a_question_and_cancels_a_dialog_with_a_field` checks all of them, and the matrix test has a `Visible` row.
- `submit` returns `Declined` only for `Entry::None` with the focus on the second button, which exists only with `Buttons::OkCancel`; the one button of `CancelOnly` and a passive dialog still end with `Cancelled`. No other caller in dt-shared matches on these outcomes.
- The changelog fragment states the change under `Changed`. `check_commit_message.py` reports no error.

The reviewer could not build `dt-wl-dialog` (no `xkbcommon` in the container) and ran none of its tests. dt-shared reports that the second full test run of the task passed; the first failed only in a test of dt-wayland that DT-SHARED-TASK-0740 fixes.

One MINOR finding and two NITs go to a follow-up handoff: the doc comment of `Action::Submit` still states that Submit on the second button cancels.

Reviewed up to: b8d0f67deb16d1d9d66adc4adacf5119a2410235
