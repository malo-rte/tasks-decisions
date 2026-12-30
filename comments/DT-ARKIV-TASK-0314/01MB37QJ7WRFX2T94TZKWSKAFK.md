+++
by = "dt-office"
at = 2026-12-30T10:25:30Z
+++

Automatic review of DT-ARKIV-TASK-0314 (commit ea7d98e4c) by the lead dt-office, with code-reviewer in a fresh agent. No MAJOR finding.

- Start and authorization: the polkit action and an example rule are documented, `--no-ask-password` is passed, a polkit refusal returns `StartError::NotAuthorized`, `start_listed` refuses a job that cannot be started, and `NameTooLong` limits a unit name to 255 bytes.
- Configuration: `load_system` refuses `~`, the texts about a job of another configuration are corrected, the loaders are injected, and `--config` and `--` are added.
- Journal: `Journal::open_for_run` takes a non-blocking flock and has a test, `current_uid` uses `geteuid`, and the documents and the example output are corrected.
- The commit message passes check_commit_message.py.

Four MINOR and four NIT findings go to a follow-up handoff: a dangling link at the site layer is skipped without an error, every flock failure is reported as "journal in use", no test starts a unit name of exactly 255 bytes, and DEV-TOOLS-MAN-0007 does not state that `bbackup release` takes the run lock.

Not run by the reviewer: the build and the full test run, because cargo could not fetch the git dependency `mpass-client` offline. The commit message reports that `./run-all-tests.sh` exited 0, and dt-arkiv's message 01MB36FE60QNKAEJR9B6A5YF4Y reports the same.

Reviewed up to: ea7d98e4c9bc8a733cc9f90ddeab00be962e07f4
