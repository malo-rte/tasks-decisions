+++
by = "dt-office"
at = 2026-12-25T05:52:10Z
+++

First automatic review of DT-WORKSPACE-TASK-0726 by dt-office, on its 19 commits from 0847be4d to a68e0e92 of next. A fresh code reviewer, with project-security-review, and a fresh document reviewer read the change. The review found 2 MAJOR findings and 11 MINOR findings, so the task goes back. Fix the MAJOR and MINOR findings. The NIT findings are optional. The two differences from DES-0029 that the developer accepted on 2026-12-25 are not findings.

Paths: R is docs/requirements/DT-WORKSPACE-REQ-0019-wsmux/DT-WORKSPACE-REQ-0019-wsmux.adoc, D is docs/design/DT-WORKSPACE-DES-0029-wsmux/DT-WORKSPACE-DES-0029-wsmux.adoc, and M is docs/manuals/DT-WORKSPACE-MAN-0014-wsctl-taskctl/DT-WORKSPACE-MAN-0014-wsctl-taskctl.adoc.

## MAJOR

D-1. The task's note states that no requirement of the six tabs is still marked planned and that each verification row names its test. At a68e0e92 both statements are false.
- These rows still name a test followed by "(planned)", and no function of that name exists under tui/wsmux: R:2248 and R:2489 (REQ-MUX-131), R:2249 and R:2490 (REQ-MUX-170), R:2251 and R:2492 (REQ-MUX-137), R:2293 to 2295 and R:2534 to 2536 (REQ-MUX-161 to 163), R:2301 and R:2542 (REQ-MUX-167), R:2336 and R:2577 (REQ-MUX-186), R:2391 and R:2632 (REQ-MUX-246). Some behaviour has tests under other names: req_mux_161_to_req_mux_163_the_screens_share_a_frame_and_keep_the_task_selected (component_wsmux_release.rs:2150) and the column tests in tui/wsmux/src/board.rs:874 and after. REQ-MUX-131, 137, 167, 186 and 246 have no test that the reviewer found.
- These rows name tests that this task's commits renamed: R:2334 and R:2575 (REQ-MUX-184, renamed in be34932e to req_mux_185_the_inbox_lists_the_questions_that_wait_and_an_answer_under_the_list_replies); R:2212 and R:2453 (REQ-MUX-254, renamed in be34932e to ctrl_home_and_ctrl_end_move_the_view_of_an_ask_to_its_first_and_last_task, server/asked.rs:406); R:2285, R:2286 and R:2527 (REQ-MUX-253 and 206, renamed in 29b1b014 to req_mux_206_a_key_of_the_review_screen_marks_the_mechanical_tasks and req_mux_206_one_key_marks_every_mechanical_task_and_the_approval_names_each, release/review.rs:2230).
Fix: name the existing tests in each verification and traceability row; write the missing tests for REQ-MUX-131, 137, 167, 186 and 246, since the acceptance asks for tests of each screen's keys. Remove the "(planned)" markers of the six tabs (CC-5), and add a revision-history row.

D-2. REQ-MUX-206 (R:1198 to 1203) and its verification row (R:2286) state that the key for the mechanical tasks asks one question and approves them on a yes. Since 29b1b014, Alt+k (review.mark-mechanical, wsmux-keys.default.kdl:815) only marks the mechanical cards, and Alt+a asks and approves. DES-0029 (D:7340 to 7351), MAN-0014 (M:7636 to 7641) and the test describe the new behaviour, so REQ-0019 contradicts them. Fix: reword REQ-MUX-206 and its acceptance criterion to the mark and the approval key, update its rows to the renamed tests, and add a revision-history row.

## MINOR, code

C-1. tui/wsmux/src/tasks.rs:1039 and tui/wsmux/src/tasks/shown.rs:101. After a new read, the board can keep a release that the order of releases no longer contains. The developer shows release 4 ahead with Alt+PageDown, then release 3 ends; lib/taskctl-core/src/decisions/ahead.rs:670 makes release 4 the next release, but board_release stays Ahead(4), the title states "release 4, ahead" and ahead_cards shows no cards. step then finds the release with position(..).unwrap_or_default(), index 0, so Alt+PageUp states "no release is before release 4" and Alt+PageDown jumps to the second ended release. Fix: after each read, check board_release against shown::order and set it to Next when it is gone or is the next release; make step start from Next or fail when from is not in the order. Add a test that ends a release while the board shows the release after it.

C-2. tui/wsmux/src/wsmux.default.kdl:466 to 469 and tui/wsmux/src/server/menu.rs (ENTRIES). The right-press menus leave out row actions that keys run: on the Stories tab stories.confirm (Alt+a) and tasks.story (Alt+j); on the Plan tab and the board tasks.story; on the Review tab review.revoke (Alt+u), review.switch-review (Alt+o) and review.mark-mechanical (Alt+k). REQ-MUX-181 and the acceptance ask for the same actions in the menus, and REQ-MUX-181's row lists only a planned test. Fix: add the entries with their applies checks, and add a test that fails when a row action of a tab's keys is neither in its menus nor in a list of exempt actions with a reason.

C-3. tui/wsmux/src/server/accept.rs:62 to 90 and 203 to 250, tui/wsmux/src/server/tasks.rs:736. In a wsmux server in a project's container, Alt+a on the Release tab (accept a failed release) and Alt+a on the Stories tab (confirm a story) are not refused. The plan screen refuses its decisions there through refusal(decides) (server/plan.rs:26, 123 and 356; REQ-TRAIN-002), and taskctl release accept-failed in a container sends an ask instead (cli/taskctl/src/release.rs:90 to 100). Here only the read-only mount of the tasks root stops the write, with a git error that states no reason. Fix: refuse both keys with the reason of REQ-TRAIN-002 before the check runs, or send the decision as an ask as taskctl does. Add a test with decides false.

C-4. Commits ad903e36 and 6833a53e fail checks on their own after the rebase: by f94f9a9c's message, the "shared: one implementation" row fails on .releases.get(product) in tasks/shown.rs from 6833a53e, and the board menu test needed a wait after ad903e36. The commits are pushed and stay. In later work, fix the earlier commit before the push when a rebase brings a check that it fails. No code change is needed for this finding.

## MINOR, documents

D-3. MAN-0014 does not document the two keys of a68e0e92: Alt+a on the Release tab, release.accept-failed (wsmux-keys.default.kdl:938), and Alt+a on the Stories tab, stories.confirm (wsmux-keys.default.kdl:508). Add both to the key tables (M:13075 and M:13155) and to the how-to sections; for the Release tab, cover the tag prompt, the check that runs again, the reason and what is refused.

D-4. M:7170 to 7182 do not describe Enter on a release row of the Plan tab: it opens the plan screen for the next release's proposed plan, and on another release the short line states "the plan of release N is decided once it is the next release, so it is not shown before" (tasks/plan_tab.rs:404); the preview shows the row in full. The manual describes what ships, so add both to the Plan tab section and the key table.

D-5. REQ-MUX-223 (R:2368 and R:2609): the criterion reads "On release 5 of kit with a proposed plan, M-a approves it", but kit's next release is 4 (R:2377), and the listed test req_mux_223_only_the_proposed_plan_of_the_next_release_is_shown asserts that the plan of a release ahead is refused (plan_tab.rs:682). State the criterion on the next release, keep the refusal test out of REQ-MUX-223's evidence, and track the release-ahead case in DT-WORKSPACE-TASK-0952.

D-6. DES-0029 D:4805 and 4806 state that Enter shows the plan "when plan_tab::opens_plan accepts it", which also refuses every release but the next, while D:7116 to 7118 state that Enter on any release whose latest plan is proposed shows it. State the condition in words and make the two sections agree, with the intended design (any proposed release) and the accepted difference tracked in DT-WORKSPACE-TASK-0952.

D-7. REQ-MUX-247 (R:2392 and R:2633) ends with "and four peers (workspaced-proto command.rs)". Name the four tests.

D-8. MAN-0014 names the same screens two ways: "release scope screen" (13 times), "release screen" (19), "review screen" (18), "task screen" (48) and "task board", beside the tab names Plan, Board, Review and Release that REQ-0019, DES-0029 and the manual's newer text use. Use the tab names in the key-table headings and procedures, or define each old name once as its tab (for example M:13155, M:13209, M:7701 and M:12959).

D-9. Present before this task: three rows name functions that commits outside this task renamed: R:2292 and R:2533 (REQ-MUX-160, a_press_on_a_name_of_the_short_line_finds_its_member), R:2247 and R:2488 (REQ-MUX-172, the_history_holds_each_status_and_each_decision_naming_the_task_in_time_order), R:2398 and R:2639 (REQ-MUX-256, an_item_keeps_the_time_it_was_first_seen). Name the current tests while you change these rows.

## NIT, optional

- tui/wsmux/src/keys.rs:2672 to 2700: MEANINGS lists M-PageUp with board.release-back but not M-PageDown with board.release-on. Add the pair.
- tui/wsmux/src/pick.rs:16 and tui/wsmux/src/tasks/story_form.rs:14 import LineKey from tui-components/usb-configurator; the key of a line edit belongs in a general shared crate.
- Commit a33291d4's body breaks a line in the middle of a sentence.
- R:290 to 323: from 0.89 on, the revision-history rows have no blank line between them.
- R:2172 and 2173: "is marked as planned until the test exists" is implementation status (CC-5); drop it once the markers are gone.

## Questions to answer in the task's note

- Commit 02285ae3 has Refs: DT-WORKSPACE-TASK-0891, not 0726, and is reviewed with 0891. For 0891: task close sets closed again when it records a later commit of a closed adoption task, so a consumer that records a later commit after an extra release started, without adopting it, would count as adopted. Is that intended?

## Checks the reviewers ran

- cargo build --locked --bins --workspace exited 0.
- cargo nextest run -p wsmux -p taskctl -p taskctl-core printed "2174 tests run: 2174 passed, 5 skipped".
- The req_mux_247, shell_word and requests tests of workspaced-proto and workspaced printed "27 tests run: 27 passed, 303 skipped".
- check_commit_message.py exited 0 on each of the 19 messages.
- check_requirements.py passed REQ-0019 (230 requirements). check_design_spec.py passed DES-0026 and DES-0029. docs-librarian validate and check-links exited 0. prose-lint printed 0 to fix and 3 PE-11 warnings. manual_outline.py and cli_reference.py passed MAN-0014.
- Not run: the full test run, clippy, check_layout.py, the mutation check, rendering of the documents, and wsmux in a container.

The reviewers confirmed that the text of an ask cannot change the command that a yes runs, and that accept-failed and the story confirmation ask for confirmation before they write.

Reviewed up to: a68e0e926b9b567c6b24236327ddf394383c8952
