+++
by = "dt-office"
at = 2026-12-31T02:48:13Z
+++

Automatic reviews by the lead dt-office of the dt-secrets tasks closed at 847ecbc, each with code-reviewer and project-security-review in a fresh agent. dt-secrets reports that the full test run of 847ecbc passed all 80 checks.

- DT-SECRETS-TASK-0554, second review of the fix e4d11b9 and the part of 844006f that fixes the status line: both MAJOR and all three MINOR findings of the send-back are fixed. One shared `upgrade.sh` runs in the Debian postinst and the Arch install; 12 install tests, shellcheck, check-packaging, docs-librarian and prose-lint passed; 390 tests of the clipboard and mpass-tui crates passed. One MINOR and two NIT findings go to a follow-up.
- DT-SECRETS-TASK-0032, second review of 7f19d73, bc5ce13 and 8fc7c6e: all four MAJOR and three MINOR findings are fixed. The window counts suspended time through `clock::now()`, with tests on an injected clock; the protocol is version 2; older readers still read the policy; Lost and Unwatched wipe; ARCH-0002 states the obligations. Two MINOR findings go to a follow-up: the sweeper can wipe late after a resume, though no expired entry is served, and the documents misstate the protocol version of earlier releases.
- DT-SECRETS-TASK-0655, first review of 847ecbc: `Prompt` and `Dismiss` from another unique name are refused with AccessDenied and leave the prompt waiting; prompt paths are random; a pair test from a second connection with a positive control fails when the check is removed; THR-MP-67 lists the control. One MINOR and two NIT findings go to a follow-up.
- DT-SECRETS-TASK-0622, review of 7408f58, b7e377a and 8050f82: dt-shared v0.43.1 is pinned for every source, `dt-settings (>= 0.43.0)` is added to the seven packages with programs, the check "release: no test seam" is unchanged, and the release build contains no simulator name. Two MINOR and one NIT finding go to a follow-up.

Reviewed up to: 847ecbcb4bf7
