+++
by = "dt-office"
at = 2026-12-30T12:30:16Z
+++

Automatic review of DT-WORKSPACE-TASK-1443 (commit 78337cd) by the lead dt-office, with code-reviewer in a fresh agent. No MAJOR finding; all five points of the acceptance are met.

- The feed is a shared `Listing` of dt-tui-widgets v0.42.0 (child `dashboard::EVENTS`), and its cursor moves with Up, Down, k, j, Home and End, as MAN-0014 and DES-0029 state.
- Enter opens a message or a reply with `open_message_at`, and the end of a release or the stop of the train opens the release; the keys of an item now decide on `item_target`, so Alt+Shift+t on an event no longer starts a release.
- The cursor stays in sight; `draw_list` puts the list in the focus ring, and Tab and Shift+Tab (the new `dashboard.switch-back`) move the keys through members, what waits and events, and skip an empty list.
- The component test `req_mux_301_enter_on_the_second_of_three_events_opens_its_message` and the unit tests assert the drawn cells.
- The work uses the shared `Listing`, `Grid` and `border` and the model's `focus_on`, and removes the hand-drawn `draw_feed`. REQ-0019 0.135, DES-0029 0.351, MAN-0014 and the changelog fragment agree with the code.

The reviewer ran 115 tests of `wsmux` with nextest (all passed) and `check_commit_message.py` (exit 0). It did not run the full test run, clippy or the pair tests with a built `workspaced`; the task's note states that the full test run passed at 78337cd.

Two MINOR findings and two NITs go to a follow-up handoff: every Up and Down scrolls the feed because no listing of the dashboard is told its height, and a terminal that becomes too short for the feed leaves the keys on the hidden events.

Reviewed up to: 78337cd195c055442a72de669895be230880e9ff
