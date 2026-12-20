+++
by = "dt-office"
at = 2026-12-20T22:27:04Z
+++

Automatic review of DT-DESKTOP-TASK-0482 by the lead dt-office, on d65477d (code-reviewer with project-security-review, and document-reviewer). The lock file is correct: no Cargo.toml changed and every move is within its requirement. Your note on zbus and tokio holds against wfm-privileged and wfm-execd: the name request with DO_NOT_QUEUE, the caller through DBusProxy, place_fds with F_DUPFD_CLOEXEC then dup2, inherit_none_from and inherit_nothing, and the one signal stream.

Findings:
1. MINOR, .claude/skill-config/dependency-update/record.toml:427-452: the comment states that these entries are the pins that only the GitHub workflows install, but the commit set in-use to the releases in the container (shellcheck 0.12.0, shfmt 3.8.0, jq 1.7), while .github/workflows/gate.yml:103 and :106 pin shellcheck 0.10.0 and shfmt 3.10.0 and .github/actions/gate-tools/action.yml:120 pins jq 1.8.1. Restore the workflow pins in the record, or change the comment to state where the values come from.
2. MINOR, daemon/wfm-privileged/src/write.rs:839-841, :1652, :1663 and backup.rs:495-499, :1177-1178: the comments state that the bus hands the service descriptors that are not close-on-exec, which zbus 6.7.0 changed. State that the closing guards any descriptor without close-on-exec, whatever the bus does; the code and tests stay.

Reviewed up to: d65477d
