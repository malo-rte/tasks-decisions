+++
by = "dt-office"
at = 2026-12-23T06:05:16Z
+++

Automatic review of DT-WORKSPACE-TASK-0764 (47d795dc, 8bd46193) by a fresh code-reviewer and a fresh document-reviewer agent. Disposition: send back. Most of the acceptance holds in the code as read: Enter, n, w and C-] D go to the right screen or pane, a done item leaves the list, the narrow-screen columns drop in order, a fill reads no repository, the model is pure and receives the time, and the Dashboard owns its facts and listings apart from the rendering.

Code:
- MAJOR tui/wsmux/src/server/handoffs.rs:150-154: take_handoffs sets Handoffs::open to handoffs.len(), but watcher::read fills Seen::handoffs with every handoff addressed to the member, whatever its status. The column "handoffs" (server/dashboard.rs:224) therefore counts done and rejected handoffs, against REQ-MUX-256 ("its open handoffs"). Count only Status::Open, and add a server test with an open, a done and a rejected handoff that asserts 1.
- MAJOR tui/wsmux/src/server/dashboard.rs:176-181 and :222, tui/wsmux/src/dashboard.rs:215 (Clock::since), server.rs:2073: for a state without a known start (waiting, releasing, released, ended, failed, outside, unknown, a waiting session without since), the Clock records now the first time it sees the state, and it is fed only from refill_dashboard while the dashboard is shown. A member that stalls in "releasing: checking" while the developer works in a pane shows 0s on the return, and a restart of wsmux resets every time. This breaks REQ-MUX-256 ("the time it has been in that state") and the highlight of REQ-MUX-259. Take the start from the driver where it has one, or feed the Clock from the main loop on every driver poll and pane report, whatever the screen; add a test in which a leg changes phase while a pane is shown and the dashboard opens later; correct the paragraph of DES-0029.
- MINOR tui/wsmux/src/wsmux-keys.default.kdl:1278: a bare n goes to the oldest waiting item. DT-OFFICE-REQ-0001 reserves n and N outside a text field for the next and previous match of a search (REQ-KEY-200), and in 0.34 n is the verb "new". Choose a key that REQ-0001 0.34 leaves free, in line with the wsmux key table of DT-WORKSPACE-TASK-0922.
- MINOR tui/wsmux/src/server/dashboard.rs:197: an item of a waiting session without since gets since: now at every fill, so its age is always 0s, it always sorts last and n never picks it, while the member's row shows a growing time. Use the same start for both; the decision (:242) and the review items fall back to now the same way.
- MINOR tui/wsmux/src/dashboard.rs:1031: each_state_is_drawn_in_its_colour checks 8 of the 10 states; add Ended (no member of the fixture has it) and Unknown.
- MINOR tui/wsmux/src/release/review.rs:447-467: no test covers ReleaseUi::yours_to_review or the review items of dashboard_facts (Column::ToReview, Reviewer::Developer, the since). Add a test with a card for the developer, one for the lead and one in another column.
- NIT server/dashboard.rs:223-224: before the first reads the unread and handoff columns show 0, like a real zero.
- NIT server/dashboard.rs:163: awaiting_answer scans the whole task view once per pane at every fill; compute it once.
- NIT server.rs:1278: a paste on the dashboard goes through passes_to_usb_dialog; put Screen::Dashboard in the arm that returns false.
- NIT commit 8bd46193 states 22 fields of AskView; it has 21. Do not amend.

Documents:
- MINOR REQ-0019:1885, DES-0029:3960, MAN-0014:6017-6018: the documents state "released", but Release::of (dashboard.rs:340-370) counts Released and Reverted. Either state "released or reverted" in all three, or count only Released, and align the test the_header_states_the_release_its_train_the_count_and_the_next_member.
- MINOR REQ-0019:1911-1914 (REQ-MUX-259): "each state in its colour of the theme" has no pass criterion; REQ-0019 defines neither the states nor their colours, only DES-0029:3985-3999 does. List the states and their colour roles in the requirement, state in REQ-MUX-256 which state is shown when several apply, and let DES-0029 refer to it.
- MINOR REQ-0019:1907-1909 (REQ-MUX-258): the kind "answer" comes from the session's report (server/dashboard.rs:191-199), not from the reads the requirement lists, so nothing states when it leaves the list. Add the session's next report as its trigger, with a verification step.
- MINOR REQ-0019:1917-1920 (REQ-MUX-260): "health columns" is not defined; name the four columns or define the term in REQ-MUX-256.
- MINOR REQ-0019:2530, 2531, 2533: the traceability rows of REQ-MUX-256, 257 and 259 name one test "and its peers"; check_requirements.py warns that they differ from the verification rows. List the same tests.
- MINOR DES-0029:3977-3979: REQ-MUX-091 does not support "the task view follows the workspace daemon's events"; cite the task screen's refresh section (REQ-MUX-180) or drop the reference.
- MINOR DES-0029:3969 states a decision's time is the time of its ULID; the code uses ask.accepted. Write "the time the daemon accepted it".
- NIT MAN-0014:6035-6038: the list of states and colours leaves out idle, unknown, reverted, withdrawn and not sent.

Ran: check_commit_message.py on both messages (exit 0, GC-11 warnings), check_requirements.py on REQ-0019 (exit 0, warnings above), prose-lint --changed 47d795dc~1 (0 findings). Not run: cargo, the tests, validate_asciidoc.py and the render.

Reviewed up to: 8bd46193b4a2e9c6faceeaea704c774a5cd014cd
