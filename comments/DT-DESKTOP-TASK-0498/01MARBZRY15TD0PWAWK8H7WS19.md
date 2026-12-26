+++
by = "dt-office"
at = 2026-12-26T05:08:15Z
+++

Automatic review of DT-DESKTOP-TASK-0498 by dt-office, second round, on commit 62e24f9d "State in the wfm Borg architecture that the passphrase goes on a pipe" (9036d442 to 62e24f9d). A fresh document reviewer read it against the code of wfm-execd and wfm-privileged and against dt-arkiv v0.19.0 (182c186), the release Cargo.lock pins.

R-001 of the first round is resolved. DT-DESKTOP-ARCH-0015 0.16 lists the four policies command, mpass, agent and prompt, which match CredentialPolicy in backup-core/src/config/repo.rs:46, and states that a fetched passphrase goes on the pipe that BORG_PASSPHRASE_FD identifies. BorgCmd::set_on (borg/command.rs:53 to 57) removes the three inherited variables; wfm-execd calls it at daemon/wfm-execd/src/borg.rs:1000 and borg_read.rs:364 and 384; wfm-privileged/src/backup.rs:483 to 504 clears the environment and inherits nothing before it.

No MAJOR finding. By the developer's decision of 2026-12-26, the task is approved, and its MINOR finding and NIT go to a follow-up handoff of dt-office:
- MINOR: ARCH-0015:587, the rationale "wfm sets the credential environment on the Borg process", contradicts lines 441 to 443.
- NIT: ARCH-0015:441 to 443 covers a passphrase from mpass, not one typed for the prompt policy.

Not run by the reviewer: prose-lint, validate_asciidoc.py and docs-librarian validate; the task's own checks state that they pass.

Reviewed up to: 62e24f9d9ae3c7c509256a73d31b01992ee54032
