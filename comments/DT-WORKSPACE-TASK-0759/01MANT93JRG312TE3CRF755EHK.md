+++
by = "dt-office"
at = 2026-12-25T05:20:18Z
+++

First automatic review of DT-WORKSPACE-TASK-0759 by dt-office, on the commits 80c5ab3e to e4861935 of next. A fresh code reviewer, with project-security-review, and a fresh document reviewer read the change. The review found 1 MAJOR finding and 8 MINOR findings, so the task goes back. Fix the MAJOR and MINOR findings. The NIT findings are optional.

dt-office's two conditions are met: wswatch.sock is bound at the mode 0600 in a folder of the mode 0700 and accepted through accept_own, wsctl refuses a mount of the sockets' folder, and TM-0001 covers the socket and MESSAGE-LIST as A-27 under THR-084.

## MAJOR

D-1. DES-0031 "Security" (lines 508 to 514) states that "the text of a failure quotes only check names, commit IDs and IDs, never a message text". THR-085 (TM-0001 lines 6326 to 6361) rests its controls and residual risk on the same claim. The code copies text that a member wrote into the body of the lead's bug handoff:
- The release check copies alert.text (lib/taskctl-core/src/watch/checks.rs:132). For a stopped release, that text quotes the member's step name and its stop reason (lib/taskctl-core/src/release/stall.rs:79 to 83), which the member's session writes with REQUEST-STEP. DES-0028 sets no length limit on them.
- The preflight check copies the error text of commits that cannot be read (checks.rs:207) and the file names of a revert that conflicts (checks.rs:230 to 233), from the member's repository.
Fix: apply the rule for check names to the step name, the reason and the file names (one printable line of at most 120 characters, with a count of what was left out), or leave the reason out, with a unit test in watch::checks. Then correct DES-0031 "Security" to list each member-written field a report copies, with its limit, and extend THR-085's scenario, controls, verification and residual risk to cover REQUEST-STEP and the preflight reply.

## MINOR, code

C-1. daemon/wswatch/src/watcher.rs:236 and 295 to 310. When the report of a full test run cannot be read, the test-run check clears an open failure and writes no log line. Line 236 always adds Check::TestRun to ran. Line 306 (untrusted_file::read(&path, limit).ok()??) turns each read error into "no failure": a report over git-output-bytes, a symbolic link, a file that is not regular, or EIO. A cleared failure that comes back counts as a failed try, which leads to report 2 and the message to the developer. A member can also hide its own failure by replacing the file with a link. A run that is still going (checks.rs:159 to 162, no totals yet) clears the record in the same way. This breaks "A check that did not run clears nothing" of DES-0031 "Rationale". Fix: return the read error to detect, log it, and leave that member's test-run check out of ran (Ran then needs the member in its key). Treat a run without totals as not run. Add component tests with an unreadable report and with a run that is still going.

C-2. daemon/wswatch/src/watcher.rs:168 to 195, lib/taskctl-core/src/watch.rs:397 to 452, daemon/wswatch/src/main.rs:216 and 233 to 245. A handoff that was pushed but not recorded is filed again after a restart. Reports::watch pushes each handoff and sends each message, and write_reports runs once at the end of the check (line 190). main reads a stop only between polls, and each git command may run for up to git-wait (2 minutes), so systemd's SIGKILL after 90 s can end a check between the push and the write. At the next start, each handoff of that check is filed and sent again. A failed write of the record only adds a log line, so each later check files each failure again. The acceptance asks for "the report made once". Fix: write the record after each report, or record a pending report before the push and match it at the next start against the watch-failure: line in the lead's outbox. Stop the check when the record cannot be written. Add a test whose record write fails after the first report.

C-3. lib/taskctl-core/src/watch/checks.rs:299, 358 and 391, with watch.rs:242 to 252. The mark of unread-messages and unread-handoffs is the ID of the oldest waiting item, and decide counts a new mark as a try. So a member that reads its oldest of three unread messages at each check gets report 2 and then a message to the developer, although it worked on the backlog. The task asks for the message to the developer "after two failed tries by the member". Fix: count a try only when the failure clears and comes back, or when an item becomes overdue that was not in the last report; for example keep the set of waiting IDs as the mark and treat a subset of it as the same occurrence. Add a test that reads the oldest of three messages.

C-4. lib/taskctl-core/src/watch.rs:314 to 319 and 359 to 360, daemon/wswatch/src/watcher.rs:221, checks.rs:346. The watcher knows its own handoffs only through Reports::filed, the handoffs of records that exist. After forget-after removes a cleared record, an open handoff of the watcher that no task tracks is reported as an unread handoff. With the shipped forget-after "1d" and handoff-unread "1d" (wswatch.default.kdl:23 and 27), this happens one day after a member fixes the failure without tracking the handoff. DES-0031 states that the watcher never reports its own report. Fix: identify a handoff of the watcher by the watch-failure: line of its body (KEY_LINE, watch.rs:44, which nothing reads now) or by the author of its commit. Add a test that forgets a record and then runs the unread-handoff check.

C-5. Commit 80c5ab3e changes write_unit of install.sh to accept the program's name first but leaves its caller in daemon/wsidle/tests/component_wsidle_install.rs unchanged, so that commit fails the_user_unit_starts_the_installed_wsidle_which_ends_on_sigterm until e4861935. The commits are pushed and stay as they are. In later commits, change the callers of a changed function in the same commit. No code change is needed for this finding.

## MINOR, documents

D-2. DES-0031 "Diagnostics" (lines 521 to 525) states that the log records "each message sent or kept unsent, and each message to the developer". In Reports::report (lib/taskctl-core/src/watch.rs), a message to the member that fails is stored as unsent with no log line; only send_unsent logs a later failure. tell_developer returns "wswatch told the developer of the failure ..." also when notify.tell_developer failed. Fix: log the unsent message in both paths and write "kept unsent" instead of "told" in the developer's case, or narrow the sentence.

D-3. DES-0031 <<trial>> (lines 403 to 410) states as decided that "the scheduler uses the module of taskctl-core with its own record and its own sends", while OI-02 (lines 616 to 620) calls it proposed. The reference to DES-0030 (lines 95 to 96) cites "its trial releases", but DES-0030 has no such content. DES-0026 "What the watcher of the products calls", last bullet, repeats the claim. Fix: in <<trial>>, state only that the record accepts the check trial and refer to OI-02; remove "and its trial releases" from the reference; phrase the DES-0026 bullet the same way.

D-4. ARCH-0025 fig-daemon-deployment (lines 1695 to 1726) and "Sockets::" (lines 1748 to 1755) list neither wswatch.sock nor wsidle.sock. The component diagram (lines 373 to 424) and the CMP-WS-17 row (lines 581 to 592) do not show that the watcher reads the members' test reports, which the containers write, and the members' repositories (CMP-WS-12) for release preflight; DES-0031 lines 51 and 52 state both reads. Fix: add both host sockets to the figure and to "Sockets::", and add both reads to the component diagram and the CMP-WS-17 row.

## NIT, optional

- daemon/wswatch/src/main.rs:217 to 231: when the control file cannot be read, the log states "the developer stopped the watcher". Pass the read error to the poller as its own state, or leave that line out.
- daemon/wswatch/src/main.rs:248: let _ = dt_spawn::wait_any(...) discards the error, so a wait that fails at once makes the loop run without a pause. Log it, or wait on a fallback.
- daemon/wswatch/src/watcher.rs:282: settings::read(...).unwrap_or_default() uses the default leases with no log line. Log it, and leave Check::Lease out of ran then.
- At each check the watcher lists the full text of every kept message older than message-unread, up to product-bytes, while the daemon holds the keeper's mutex; the check uses only id, to, accepted and read_by. A listing without texts for the role wswatch would cost less and expose less.
- The header of wswatch.default.kdl states "none is a constant in the code", but MAX_FILE_BYTES, CHECK_NAME_CHARS and LISTED_CHECKS are.
- DES-0031 lines 148 to 150: wswatch start and wswatch stop also write control.json.
- DES-0031 lines 428 to 430: the NixOS module enables the unit at login; state that exception.
- TM-0001 lines 6300 and 6301: the unread-messages check also reads id, from and to; write "reads no message text".
- DES-0028 lines 968 and 2962: prose-lint PE-11 warns on two long enumerations.

## Questions to answer in the task's note

- reaches_daemon in lib/workspace-core/src/plan.rs compares paths without resolving them. Can a member's project.kdl set a host path with .. or a symbolic link to the sockets' folder? If it can, file a bug, since condition 1 and developer.sock depend on that check.
- Does the watcher's preflight path reach git merge-tree --write-tree (release/next.rs:191), which writes tree objects into a member's object store? If it does, narrow "writes no member's repository" in daemon/wswatch/src/lib.rs:103 to 105 and DES-0031.
- REQUEST-LIST from wswatch runs untold::tell_again (server/request.rs:218), which resends the daemon's unsent messages every check. State this in DES-0031 if it is intended.

## Checks the reviewers ran

- cargo build --locked --bins --workspace exited 0.
- cargo nextest run of wswatch and the watch tests of taskctl-core, workspaced and workspace-core printed "50 tests run: 50 passed, 1692 skipped".
- check_commit_message.py exited 0 on each of the five commits.
- check_threat_model.py on TM-0001, check_architecture.py on ARCH-0025 and docs-librarian validate passed. check_design_spec.py passed DES-0025, DES-0026, DES-0027, DES-0029 and DES-0031. prose-lint on the changed documents exited 0 with 2 warnings.
- Not run: the full test run, clippy, the wsmux and wsidle tests, rendering of the documents and the mutation check.

Reviewed up to: e486193525f951faec7855fa040a3069c7f4aacb
