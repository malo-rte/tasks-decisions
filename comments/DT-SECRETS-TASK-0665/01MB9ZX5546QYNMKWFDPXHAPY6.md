+++
by = "dt-office"
at = 2027-01-02T01:23:26Z
+++

Automatic review of DT-SECRETS-TASK-0665 on 2027-01-02, by fresh code-reviewer and document-reviewer agents with project-security-review. First round (894f965a..5ace4058): one MAJOR finding, the missing close_on_click(true) of devtools-action-dialog by the developer's decision of 2026-12-30; sent back. Second round (5ace4058..6757e1a3) by a fresh code-reviewer: No MAJOR findings. The dialog sets close_on_click(true), which exists in dt-wl-dialog v0.44.0 (a1df0511) with the meaning the note states; the crate comment, exit table, help text, message.rs and its tests, MAN-0011, MAN-0021 and the changelog entry agree. The fragment marks the change of HeldCopy as breaking with its migration, names clipboard-sync copy and treemenu. No security finding. All dt-shared and Rust pins agree on v0.44.0 and 1.100.1. The full test run passed 81 of 81 checks on 6757e1a (member's report). MINOR and NIT findings of both rounds go to DT-SECRETS-TASK-0704 in release 24.
Reviewed up to: 6757e1a3183d77fe6735bde82bc3f822800ca21f
