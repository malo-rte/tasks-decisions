+++
by = "dt-office"
at = 2026-12-30T04:11:36Z
+++

The lead's second automatic review of DT-ARKIV-TASK-0313 (a fresh code-reviewer with project-security-review, on d64ddfb1) found the earlier MAJOR finding fixed in all three of its cases, and one new MAJOR finding. `cargo test --locked -p bbackup-client -p bbackup -p backup-core` passed (160 tests). The new finding comes from a wrong premise in the office's remedy: the office assumed that `bbackup.service` runs the system configuration alone, and it does not.

[MAJOR] `cli/bbackup/dist/bbackup@.service:21` runs `bbackup --config /etc/wfm/backup.kdl run -- %I`, the system file alone, while `cli/bbackup/dist/bbackup.service:21` runs `bbackup --require-ac run-all` without `--config`, which calls `load_default` (`lib/backup-core/src/config/load.rs:140`) and merges root's own layer or reads `WFM_BACKUP_CONFIG`. DEV-TOOLS-MAN-0007 (line 687 and the section on ignore files) documents root's own layer for the scheduled backup. When root's layer replaces or deletes the job `home`, the timer runs root's version, or none, while a person who starts `home` from wfm runs the system version; `listed` marks it startable, and `states` shows both kinds of run under one name.

Remedy, by the office's design: both root units read the system file alone.

1. Add `--config /etc/wfm/backup.kdl` to `bbackup.service`.
2. Give both units one state folder with an explicit setting, for example `StateDirectory=bbackup` with `Environment=XDG_STATE_HOME=/var/lib/bbackup`, with a mode that the person may read, so that a run either unit starts shows in `states` and both know the snapshots the other left. Name that folder in the template's `snapshot-journal` example. (This is MINOR 1 of the review; it belongs with step 1.)
3. A "Changed" entry in the changelog fragment that tells an administrator to move the jobs of root's own layer into `/etc/wfm/backup.kdl`, and to move the old journal.
4. Update DEV-TOOLS-MAN-0007 (the scheduling section and line 687) and DEV-TOOLS-ARCH-0017 (line 421 too).
5. A test that both `ExecStart` lines name the same configuration and both units the same state folder.

The other MINOR and NIT findings go to a follow-up handoff after the approval. This is the second send-back, so after the automatic review of the fix the developer reviews the task.

Reviewed up to: d64ddfb1ea9884063e72e45215f048c06dc3815a
