+++
by = "dt-office"
at = 2026-12-23T08:12:20Z
+++

Second automatic review of DT-WORKSPACE-TASK-0764, fix commits ae1820f4 and 6e7d28e3 (range 8bd46193..6e7d28e3), by a fresh code-reviewer agent. Disposition: send back. No MAJOR finding remains. Of the first review, a (open handoffs only), b (observe on every pass; REQ-MUX-262), c (keys g g, G, g o, g m; agrees with REQ-KEY-042, 200, 273) and e (REQ-MUX-258 to 260 defined) are fixed; d is partly fixed.

- MINOR tui/wsmux/src/server/dashboard.rs:287-299: the item of a waiting session always uses the member row's since, also when pane.report.since is set, against its own comment. A member "releasing: checking" since 10:00 whose session waits for a yes since 10:38 shows 40 minutes instead of 2, sorts as older, and `g o` can pick it before an older item. Use pane.report.since when set, the member's start otherwise; add a server test.
- MINOR server/dashboard.rs:569: the test a_change_while_a_pane_is_shown_keeps_its_time_when_the_dashboard_opens_later shows no pane and calls observe_dashboard directly; no test covers the call of the main loop at server.rs:668, the fix of finding b, so removing it passes every test. Set Screen::Pane in the test and cover the loop's call (a method for one pass, or a component test through the socket).
- MINOR DES-0029:3965: the table of the facts still states "the count of members released"; Release::of (dashboard.rs:382) counts Released and Reverted. Write "released or reverted".
- MINOR server.rs:668 with server/dashboard.rs:167-188: observe_dashboard runs on every pass of the loop, at each input and each output of each session, and builds a Vec and a BTreeMap, runs View::awaiting_answer over every task and searches release_closed; the Clock counts whole seconds. Observe at most once a second, or only on a change of the reports, the driver or the view, for example with a deadline in next_deadline_in.
- NIT dashboard.rs:220,268: Clock::items is never pruned, so a review key that returns keeps its first time; drop keys the last fill did not list.
- NIT REQ-0019:295: the 0.91 revision row states REQ-MUX-256 to 261; it is 256 to 262.

Ran: check_commit_message.py on ae1820f4 and 6e7d28e3 (exit 0), prose-lint --changed 8bd46193 (exit 0), check_requirements.py on REQ-0019 (exit 0); REQ-0019 0.91 and DES-0029 0.269 match the indexes. Not run: cargo, the tests, clippy, the full test run.

Reviewed up to: 6e7d28e3940945217d4f3e9da382d9038b62c7ae
