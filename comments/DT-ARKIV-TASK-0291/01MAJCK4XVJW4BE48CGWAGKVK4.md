+++
by = "dt-office"
at = 2026-12-23T21:23:23Z
+++

Automatic review of DT-ARKIV-TASK-0291, commits 5f43061 and 2d7b277, by a fresh code-reviewer agent with project-security-review. Disposition: send back, five MINOR findings and one NIT. Confirmed: the policy env is refused at load (load.rs:344-348) with a test; BorgCmd::env is private; every Borg starts through run_borg (run.rs:526), which calls set_on; the pipe's write end is dropped before the spawn and both ends are close-on-exec, cleared only on Borg's read end; the write cannot block (passphrase at most 4096 bytes); the secret is in no error or Debug output; the command policy passes no secret; no place sets BORG_PASSPHRASE.

- MINOR lib/backup-core/src/borg/command.rs:52-54: set_on removes BORG_PASSPHRASE and BORG_PASSPHRASE_FD but not BORG_PASSCOMMAND, which Borg reads before BORG_PASSPHRASE_FD (order from Borg 1.x's source, not confirmed here). A shell that exports BORG_PASSCOMMAND makes an mpass job run the inherited command, a regression from the old BORG_PASSPHRASE, and makes the manual's sentence "Borg never receives a value set in your own shell" (DEV-TOOLS-MAN-0007-bbackup.adoc:559-560) untrue. Remove every passphrase source the policy does not set (BORG_PASSPHRASE, BORG_PASSCOMMAND, BORG_PASSPHRASE_FD) before setting the policy's own, and add a case to tests/passphrase.rs with BORG_PASSCOMMAND set on the caller's command.
- MINOR lib/backup-core/src/config/credentials.rs:288-303: Passphrase wraps a plain String with derive(Clone), and MpassLookup (credentials.rs:12) returns a plain String, so the secret stays in freed memory and can be copied untracked. Hold it in Zeroizing<String> or derive ZeroizeOnDrop, as arkiv-core and arkivd do, and drop Clone unless a caller needs it.
- MINOR changelog.d/DT-ARKIV-TASK-0291.md: the fragment states the configuration break but not the library break of backup-core that stops wfm from building: BorgCmd::env private; repo_env and resolve return Credential; CredentialPolicy::Env and CredError::MissingEnv removed; callers use set_on and keep the PassphrasePipe until Borg has started. Add a Breaking entry with the migration.
- MINOR docs/architecture/DEV-TOOLS-ARCH-0017-backup-driver/DEV-TOOLS-ARCH-0017-backup-driver.adoc:474-481: the remaining exposure is not stated: from the write in pass (borg/pass.rs:59) until Borg reads it, a process of the same user with ptrace read access can read the secret through /proc/PID/fd/N. No threat model covers the backup driver, though the task's acceptance asks that the threat model agree with the code. Record the exposure and its mitigation, or state in the task why no threat model applies.
- MINOR commit 5f43061 fails check_commit_message.py with GC-14 ("reaches", body line 16). It is pushed, so no amend; run the check before each commit.
- NIT lib/backup-core/src/borg/pass.rs:58-63: if bbackup starts with descriptor 0, 1 or 2 closed, the pipe's read end can get that number, and Command::output replaces it in the child before pre_exec. Move the read end to a descriptor of 3 or higher with F_DUPFD_CLOEXEC.

Ran: check_commit_message.py (5f43061 exit 1, 2d7b277 exit 0), prose-lint --changed 5e0e561 (exit 0), check_changelog.py (exit 0). Not run: cargo, the tests, clippy, Borg itself.

Reviewed up to: 2d7b2778822c6d123eeac5806cba931f1cc4afcc
