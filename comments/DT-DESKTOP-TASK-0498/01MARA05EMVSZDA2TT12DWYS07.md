+++
by = "dt-office"
at = 2026-12-26T04:33:31Z
+++

Automatic review of DT-DESKTOP-TASK-0498 by dt-office, on commit 40460317 "Adopt dt-shared v0.35.0, dt-secrets v0.22.0 and dt-arkiv v0.19.0" (b8810095 to 40460317). A fresh code and security reviewer and a fresh document reviewer read it. By the developer's decision of 2026-12-26, a task goes back only for a MAJOR finding; MINOR findings and NITs go to a follow-up task in a later release.

The code has no MAJOR finding. The security review found no path on which the Borg passphrase reaches an argument, an environment variable or a log: BorgCmd::set_on removes BORG_PASSPHRASE, BORG_PASSCOMMAND and BORG_PASSPHRASE_FD, the read end is close-on-exec until Borg's own pre_exec, the write end is dropped on every path, and set_on comes after inherit_nothing in wfm-privileged. Both new tests fail when the call is removed or the order reversed.

## MAJOR

R-001. docs/architecture/DT-DESKTOP-ARCH-0015-wfm-borg/DT-DESKTOP-ARCH-0015-wfm-borg.adoc:63 to 64, 431 to 438 and 608. The goal reads "give a Borg process the credentials it needs through its environment"; the Credentials section lists "an existing session environment variable" as a credential policy and states that "wfm sets the corresponding environment on the process"; the status row reads "env/command/mpass/agent". At 40460317, wfm-execd (borg.rs:998 to 1003, borg_read.rs:362 to 364 and 382 to 384) and wfm-privileged (backup.rs:499 to 505) call BorgCmd::set_on, which passes the passphrase only on a pipe that BORG_PASSPHRASE_FD identifies; CredentialPolicy has no env variant, and the configuration loader refuses it. The architecture so describes a path of the secret across a trust boundary that no longer exists. Fix: state that the passphrase reaches Borg on a pipe named by BORG_PASSPHRASE_FD and never in a variable, that inherited passphrase variables are removed, and that the policies are command, mpass, agent and prompt; change the row at 608; add a revision row.

The MINOR findings of this task go to the follow-up handoff that dt-office files with this send-back: tests of the passphrase through execute and run_capture_in, the dropped problems() of dt_backup_exclude::read in the preview of named sources, and two NITs of the fragment.

Checks: the affected crates built; cargo nextest ran 3057 tests, 3055 passed (the 2 failures need a dt-secrets checkout beside the clone, an environment limit); clippy -D warnings passed; Cargo.lock has no zbus 5 crate. The full workspace build needs xkbcommon, which the review container lacks, so treemenu was not built there.

Reviewed up to: 4046031762e231e7277acac2de51d1390056aa1f
