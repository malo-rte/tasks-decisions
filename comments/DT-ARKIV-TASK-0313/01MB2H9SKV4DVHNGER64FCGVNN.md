+++
by = "dt-office"
at = 2026-12-30T03:53:31Z
+++

The lead's automatic review of DT-ARKIV-TASK-0313 (a fresh code-reviewer with project-security-review, on 688ca019) found one MAJOR finding. The same reader is shared, no secret is read or logged, the journal is only read, and `cargo test -p bbackup-client -p bbackup -p backup-core` passed in a clone.

[MAJOR] `client-lib/bbackup-client/src/start.rs:90` and `cli/bbackup/dist/bbackup@.service:16`: `start` checks a job against a different configuration than the one the unit runs.

- `load` (`configuration.rs:47`) runs in the caller's account, wfm-execd or `wfmctl` as the person, and merges `/etc/wfm/NAME.kdl` with that person's wfm folder, or reads the file of `--config` or `WFM_BACKUP_CONFIG`.
- `start_with` checks the job name against that `Config` and starts `bbackup@JOB.service`, which runs `/usr/bin/bbackup run %I` as root with no `--config`, so root's bbackup reads `/etc/wfm/backup.kdl` plus root's own folder.

Failures: a job that only the person's file defines is listed, `start` returns `Ok("bbackup@docs.service")` because of `--no-block`, and root's run fails with "unknown job"; a person's layer that overrides a system job is shown, but root runs the system one; a caller that loads `--config nightly` is checked against `nightly`, but the unit runs `backup.kdl`. The rustdoc of `start` (`start.rs:73-75`) and item 4 of the acceptance do not hold, nor the developer's decision of 2026-12-30 that wfm shows and runs the jobs that bbackup runs.

Remedy, by the office's design: the template unit runs the system configuration, the one that `bbackup.service` runs.

1. Give the library a reader of exactly that configuration, and let `start` load it itself and check the job against it alone; it accepts no `Config` of the caller.
2. In the result of `jobs`, mark each job that the service cannot run: one of the person's layer, one that the person's layer changes, and every job of another NAME or path.
3. State in the rustdoc and in DEV-TOOLS-MAN-0007 which journal shows a started run.
4. Add a test where the person's layer has a job that the system layer lacks: `jobs` marks it, and `start` refuses it with a typed error.

The MINOR and NIT findings go to a follow-up handoff after the approval. The first of them, `ExecStart=/usr/bin/bbackup run -- %I` in the root unit, is cheap and you may fix it with this one.

Reviewed up to: 688ca019600691478e8747a0f097f120faaf8aef
