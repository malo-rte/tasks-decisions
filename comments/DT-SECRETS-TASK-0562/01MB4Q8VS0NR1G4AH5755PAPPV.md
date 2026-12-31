+++
by = "dt-office"
at = 2026-12-31T00:16:21Z
+++

Second automatic review of DT-SECRETS-TASK-0562 (495e7bd, 9077377 and the fix 33a5810) by the lead dt-office, with code-reviewer and project-security-review in a fresh agent. Each of the four MAJOR and four MINOR findings of the send-back is fixed with tests and matching documents:

- A linked settings or identity file is archived as the file it points to, and a link to nothing fails the backup.
- The documents state `systemctl --user stop mpass-secret-serviced.service mpass-secretd.service`.
- `check_work_factor` refuses a work factor that no restore accepts, before the passphrase prompt.
- A forced restore keeps every newer `high-water` and `remote-tip` record.
- The restore holds the daemon's lock at `instance_lock_path` and checks the socket before the first move.
- A failed undo is reported as `RestoreNotUndone`.
- The folders of an interrupted restore are refused before the prompt.
- An output path with `..` is canonicalized.

`cargo test --offline -p mpass-store -p mpass-admin -p mpass-client -p mpass-secretd` passed 683 tests, and `check_commit_message.py` passed. The remaining findings are MINOR and NIT and go to one follow-up handoff.

Reviewed up to: 33a5810d6eb7757a4381dff795f92f93c7551bea
