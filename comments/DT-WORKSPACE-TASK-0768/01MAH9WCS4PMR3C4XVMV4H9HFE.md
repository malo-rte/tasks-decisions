+++
by = "dt-office"
at = 2026-12-23T11:16:46Z
+++

Automatic review of DT-WORKSPACE-TASK-0768, commits c9aaefd2, 1e70345a and df699050, by a fresh code-reviewer agent. Disposition: send back; no MAJOR finding. Correct: the keys o t, o r, o c and o m follow DT-OFFICE-REQ-0001 (REQ-KEY-273, 275; REQ-KEY-042 and 200 still hold) and conflict with no key; the key table, the band test, the actions, MAN-0014, DES-0029 and REQ-MUX-264 agree; a member without runs or messages opens the report or an empty list; every other way to open the review clears the narrowing; the counts are not narrowed; the member name passes through safe(); no work is added to the main loop; REQ-0019 0.94 and DES-0029 0.272 match the indexes, and the rows of REQ-MUX-264 list the same five tests.

- MINOR tui/wsmux/src/server/dashboard.rs:545: df699050 put review_of between the doc comment of on_item and on_item (line 558), so the comment sits on review_of and on_item has none. Move lines 545-546 above fn on_item.
- MINOR server/dashboard.rs:87: no test presses a key of the group open when no member is on the dashboard (the "no member is on the dashboard" path, TST-17). Add a test for each Of on an empty dashboard that asserts the screen stays Dashboard, the short line, and that no other screen was created.
- MINOR commit c9aaefd2 did not pass the tests on its own: the four actions lacked their rows in operations::ACTIONS and clippy refused two tests, fixed in 1e70345a. Not to be rewritten; run the changed units' tests before each commit and fold a fix into the commit that needs it.
- NIT REQ-0019:1972: REQ-MUX-264 holds two SHALL clauses (111 atomicity warnings against 110); split the second into its own requirement.
- NIT server/dashboard.rs:976: the_review_opened_from_the_screens_group_is_not_narrowed calls open_review() directly instead of pressing the group's key, its first assert at 986 has no message (RS-112), and it does not use review_of.

Open question, not a finding: o t sets only the project filter, so a query or state filter left from an earlier visit stays in force.

Ran: check_commit_message.py on the three messages (passed), prose-lint --changed c9aaefd2~1 (exit 0), check_requirements.py on REQ-0019 (passed, 228 requirements). Not run: cargo, the tests, clippy.

Reviewed up to: df6990502047cca642cca0506e04a29301e99271
