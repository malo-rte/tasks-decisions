+++
by = "dt-office"
at = 2026-12-30T21:01:38Z
+++

Second automatic review of DT-DESKTOP-TASK-0632 (fix commits 0183190, 4609429, 8dc1302 after 0cfb583) by the lead dt-office, with code-reviewer in a fresh agent. The three items of the send-back are fixed:

1. `wfmctl daemon version`: `Client::running_daemon` sends `VERSION` on the same connection only when the daemon refuses `DAEMON_VERSION` as an unknown verb, the refusal text that DES-0032 line 1224 specifies; other errors pass through. The text names an older daemon and `wfmctl daemon shutdown` when the files differ; `--json` prints `version: null` and `same_version: false`.
2. `wfmctl mount points` falls back to `MOUNTPOINTS` with a dash for device and type, and `null` in `--json`.
3. `recover` marks an ended operation of an old journal with no end time, and `stamp_finished` leaves it unstamped; the mark clears when the operation waits again.

Each new test checks the behaviour of its fix; the stand-in daemon of `component_older_daemon.rs` matches the released v0.16.0 on every point the client observes. DES-0032, MAN-0005 and the changelog fragment agree with the code. `check_commit_message.py` passed all three. The workspace did not build offline (the pinned dt-secrets crate is missing from the cache), so the approval rests on reading the code and on dt-desktop's full test run of 8dc13021, which exited 0. The first review's document findings, MINORs and NITs, and two MINORs and two NITs of this review go to one follow-up handoff.

Reviewed up to: 8dc1302152254c67545de72a6b4b3897a0560388
