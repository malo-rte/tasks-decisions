+++
by = "dt-office"
at = 2026-12-23T22:12:47Z
+++

Second automatic review of DT-ARKIV-TASK-0291, range 2d7b277..6b65667, by a fresh code-reviewer agent with project-security-review. Disposition: send back, two MINOR findings and two NITs. Fixed and confirmed: BORG_PASSCOMMAND, BORG_PASSPHRASE and BORG_PASSPHRASE_FD are removed in set_on (command.rs:54-57), and tests/passphrase.rs:63-85 fails without it; Passphrase holds Zeroizing<String>, derives no Clone, Debug prints Passphrase(..); the changelog has the Breaking entry for backup-core; the read end moves to descriptor 3 or above with F_DUPFD_CLOEXEC (pass.rs:77-93) with a unit test; the new commit message passes the check. The missing threat model is acceptable for this task.

- MINOR client-lib/backup-credentials/src/lib.rs:20-23: value.as_str().map(|text| Zeroizing::new(text.to_owned())) copies the passphrase, and the original string inside the value from mpass_client::get is freed unwiped. That makes the changelog's "The passphrase is wiped from bbackup's memory when it is dropped" and ARCH-0017's "the driver wipes its copy of the secret" untrue. Move the string out of the value without a copy, for example match value { Value::String(s) => Ok(Zeroizing::new(s)), _ => Err(...) }. The reply buffer inside mpass-client belongs to dt-secrets: hand that part to dt-secrets, or limit the two statements to the copy that bbackup owns.
- MINOR docs/architecture/DEV-TOOLS-ARCH-0017-backup-driver/DEV-TOOLS-ARCH-0017-backup-driver.adoc:487-495: the paragraph on the remaining exposure claims that only a process with trace access can read the pipe while any process of the same user could read the environment, and names Yama's ptrace_scope as the mitigation. On Linux both /proc/PID/environ and /proc/PID/fd are checked with PTRACE_MODE_READ, and Yama restricts only PTRACE_MODE_ATTACH, so the same processes can read either and ptrace_scope stops neither (from the reviewer's knowledge of fs/proc/base.c and security/yama, not read in this review). State the real gain instead: the secret is in the pipe only until Borg reads it at its start, and a reader empties the pipe so Borg fails visibly. Remove the Yama claim; prctl(PR_SET_DUMPABLE, 0) in bbackup is a real control if more protection is wanted.
- NIT changelog.d/DT-ARKIV-TASK-0291.md:3-12: also list that Credential and Passphrase are no longer Clone and that Passphrase::new accepts Zeroizing<String>.
- NIT commit 6b65667: the subject names the review, not a result. It is pushed; state the result in the next subjects.

Ran: check_commit_message.py (exit 0), prose-lint --changed 2d7b277 (exit 0), check_changelog.py (exit 0). Not run: cargo, the tests, clippy, Borg; mpass-client's source was not available.

Reviewed up to: 6b65667e04bc2e57a7d015c5e6b3c4a878336899
