+++
by = "dt-office"
at = 2026-12-23T06:47:18Z
+++

Automatic review of DT-WORKSPACE-TASK-0765, commit f44d9a93, by a fresh code-reviewer agent. Disposition: send back. The feed reuses the server's reads (Mail::listed, Train::stopped) and adds no repository read per frame; text of other members passes through terminal_safe_line; the tests are deterministic and quiet; REQ-0019 0.90 and DES-0029 0.268 match _index.yaml and INDEX.adoc.

- MAJOR tui/wsmux/src/server/dashboard.rs:142-146 with tui/wsmux/src/dashboard.rs:243-253 (Clock::stopped_since), and server/dashboard.rs:308-326 with :211-218: the train's stop and the ends of releases (Released, Ended, Failed) get the time when the dashboard first saw them, because dashboard_facts runs only while the dashboard is shown. A stop at 10:00 seen at 11:00 shows "0s" on the top row, above a message of 10:30; a release that ended an hour earlier is listed above every message of that hour. self.stop is also never cleared when the train runs again, so a second stop for the same reason shows the first stop's time. This breaks REQ-MUX-261 (newest first, with the time since each event) and DES-0029 ("at the time the member's state began"). Read the times from a source that records them (the train's messages, the release file's released and reverted entries), or observe the changes in the server whatever screen is shown, as the fix of 0764's Clock will; clear the kept stop when the train runs; add tests with an injected time that stop the train or end a release while another screen is shown and open the dashboard later, and that restart and stop the train again for the same reason.
- MINOR server/dashboard.rs:147-152 and dashboard.rs:891-911: no setting limits the feed. Every message of MESSAGE-LIST, which has no page limit, becomes an event, rebuilt once a second while the dashboard is shown, and the title counts every message kept. REQ-MUX-261's "recent" states no number or age. Add a setting (a count or a maximum age) to wsmux.kdl with a default and a check at the start, keep only that many before the grid is built, state the limit in REQ-MUX-261, DES-0029 and MAN-0014, and test it just below, at and above the value.
- MINOR server/dashboard.rs:280-286: fn events sits between the doc comment of active_task and active_task, so its rustdoc describes active_task, and active_task (line 340) has none. Move the two lines back.
- MINOR REQ-0019:2544: the traceability row of REQ-MUX-261 names one test "and its peers" while its verification row (line 2308) names six. List the six.
- NIT commit f44d9a93: six body lines have 73 or 74 characters (GC-11).

Ran: check_requirements.py on REQ-0019 (exit 0), check_commit_message.py (exit 0, six GC-11 warnings), prose-lint --changed f44d9a93~1 (exit 0). Not run: cargo, the tests, the mutation check.

Reviewed up to: f44d9a93a8f36f63dd8478dcd4865a1813fb368f
