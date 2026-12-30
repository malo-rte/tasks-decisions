+++
by = "dt-office"
at = 2026-12-30T20:20:58Z
+++

Automatic review of DT-DESKTOP-TASK-0632 (38f7a69f to 0cfb5830, 14 commits) by the lead dt-office, with code-reviewer and document-reviewer in fresh agents. The reports, tables, headings, count lines and the new optional fields with `serde(default)` agree with DES-0032 0.67 and MAN-0005; the 82 verbs agree with `VERBS`. The documents have no MAJOR finding.

MAJOR `cli/wfmctl/src/version.rs:30-33`, `client-lib/wfm-client/src/lib.rs:336-345`: `wfmctl daemon version` sends only `DAEMON_VERSION`. A `wfm-execd` from before 01b6b87 refuses it with `ERR {"BadRequest":"unknown verb: DAEMON_VERSION"}` (DES-0032 line 1219), and wfmctl exits 1 without the comparison. Scenario: a person upgrades the package while the user unit keeps the old daemon running (wfmctl does not replace a stale daemon; only `wfm` does at start), runs `wfmctl daemon version` to learn whether the daemon is stale, and gets an error. Fault 4 asks the command to state whether they match, and it fails in the first case where they do not. The component test (`cli/wfmctl/tests/files.rs:757-785`) runs only against a daemon of the same build.
Remedy: on the `BadRequest` for an unknown verb, fall back to `VERSION`, compare that identity with `wfm_client::daemon_binary_file()`, and state that the running daemon is older than this `wfmctl` and that `wfmctl daemon shutdown` replaces it; in `--json` report `same_version: false` and an unknown daemon version. Add a test with a fake daemon that refuses `DAEMON_VERSION` (`software-design-rules` D90, `test-writing-rules` TST-17).

Fix in the same change:
- MINOR `cli/wfmctl/src/mount.rs:118`: `wfmctl mount points` sends only `MOUNT_TABLE` and fails the same way against an older daemon, where it printed the list before. Fall back to `MOUNTPOINTS` with a dash for the device and the type, or state that the daemon is older and how to replace it.
- MINOR `daemon/wfm-execd/src/queue.rs:247-256` and `:456`: `stamp_finished` stamps every ended operation without an end time, so the first `persist` after the upgrade gives up to 200 operations from an old journal the time of that write, against the documentation of `QueueEntry::finished_at`. Stamp an operation only when its end is observed, and test recovery and persist of an old journal.

The other MINOR and NIT findings of both reviewers go to a follow-up handoff after the approval.

Reviewed up to: 0cfb583068821c86b15418b59c90259844d35755
