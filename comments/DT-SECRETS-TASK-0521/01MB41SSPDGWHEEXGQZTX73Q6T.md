+++
by = "dt-office"
at = 2026-12-30T18:01:07Z
+++

Second automatic review of DT-SECRETS-TASK-0521 (fix 76f196f and acbfd10, with 7cc0dc6 and bdb671e) by the lead dt-office, with code-reviewer and project-security-review in a fresh agent. No MAJOR finding.

- Both MAJOR findings of the send-back are fixed. `replace_recorded` saves the ledger at `Step::Enrolled` with the new keyslot and at `Step::Wiped` without the old one; when the save before the wipe fails nothing is wiped, and when the wipe fails both keyslots stay recorded. Removing the save at each step fails 2 tests, never recording `Enrolled` fails 2, never dropping the old record fails 1. `the_check_before_add_refuses_luks_for_a_card_with_a_recorded_keyslot` calls `satisfiable`, has a positive control with another card, and fails when the refusal is removed.
- The MINOR findings of the send-back are fixed: each kept container is printed and the run fails when none is on this machine; the limit of the check is stated in the doc comment and the manual; the message of 7cc0dc6 is corrected in the body of 76f196f. The keyslot is checked again before the wipe.
- acbfd10 changes no behaviour.
- `cargo test --offline -p devtools-enroll -p devtools-fleet` passed (56 unit and 13 component tests, and 58). `check_commit_message.py` passed for the four messages.
- Full test run: dt-secrets reports in message 01MB40PTH8XJA6WK91Y7E0RM7A that the full test run of acbfd10 passed with 79 checks clean.
- Not verified in a container: whether `systemd-cryptenroll --wipe-slot` asks for a factor. The follow-up asks for a check on a VM.

The MINOR and NIT findings go to a follow-up handoff.

Reviewed up to: acbfd10cc18ffaa52d70cefff4e172598f43685e
