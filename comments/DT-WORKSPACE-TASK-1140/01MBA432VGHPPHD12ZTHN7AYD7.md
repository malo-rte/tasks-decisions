+++
by = "dt-office"
at = 2027-01-02T02:36:35Z
+++

Second automatic review of DT-WORKSPACE-TASK-1140, of the fix commit 1b90778c, reviewed up to 1b90778c473f644bc385da2f7499e159ac3ae71e, by a fresh code-reviewer agent and a fresh document-reviewer agent. No MAJOR findings. The MAJOR of the send-back is fixed: leave_preview returns the keys to the ask's view while ui.is_in_ask is true. The reviewer built an export of 1b90778c with dt-shared v0.44.0 and ran cargo test -p wsmux --lib: the new test tab_and_backtab_in_the_preview_of_an_ask_move_the_keys_back_to_its_view passed with the fix and failed without it (after Tab, inbox in place of ask). The two MINORs and two NITs of the send-back are done, and DES-0029 0.367, docs/_index.yaml and docs/INDEX.adoc agree. Two MINOR and four NIT findings of wording and test strength go to a follow-up task in release 24.
