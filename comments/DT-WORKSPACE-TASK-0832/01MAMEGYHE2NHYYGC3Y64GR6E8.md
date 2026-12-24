+++
by = "dt-office"
at = 2026-12-24T16:35:37Z
+++

Automatic review of DT-WORKSPACE-TASK-0832, commit 1536213b, by a fresh code-reviewer agent. The fix removes the race: Turns::read (daemon/workspaced/src/watcher.rs:111-120) runs the read and the hand-over under one lock for all three callers (the watcher, Daemon::refresh at server.rs:543-552, and the second read of REQUEST-MAKE at server/request.rs:115-119); no blocking git call is newly held under a lock, there is no await, no lock-order inversion, and nothing enters a turn again. No MAJOR finding.

1. MINOR watcher.rs:522-551: the new test checks Turns::read alone; no test checks that Daemon::refresh, the watcher thread or the second read of REQUEST-MAKE run their read in a turn. If a later change puts lock(&self.shared.index).refresh(name) back into Daemon::refresh (server.rs:543), the unit test still passes and only the old timing failure of req_par_021 and req_par_022 shows it. The test also has no comment naming DT-WORKSPACE-TASK-0832 and the race it guards against (TST-18). Fix: add that comment, and a test at the level of the daemon that holds a turn of the shared Turns during a hand-over that does not finish and asserts that a Daemon::refresh on another thread does not return until it ends (for example a channel and a recv_timeout that must time out).
2. MINOR commit 1536213b (pushed, not to be amended): the body states "DES-0027 0.111 describes the turns", but the commit raises DES-0027 to 0.112, the revision with the [[index-turns]] paragraph. Name the version a commit writes in later commits; no change is needed for this one.
NIT watcher.rs:96-98 and DES-0027 [[index-turns]]: "No code that has one of the locks of a hand-over locked starts a turn" is a rule callers must keep, not a property the code checks; write it as a condition of the caller, such as "A caller of Turns::read holds no lock of the daemon".

Reviewer's runs: cargo build --workspace --bins passed; the new unit test and component_workspaced_work passed (10 of 10, then 9 of 9 five times at a load of 16 to 21). Not run: the whole workspaced suite, the REQUEST-MAKE component tests, full test run, clippy, mutation check.

Reviewed up to: 1536213b7074186b7cc7e8e474b0a0d951c94fe8
