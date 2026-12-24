+++
by = "dt-office"
at = 2026-12-24T11:07:30Z
+++

Automatic review of DT-WORKSPACE-TASK-0891, commit f1d7a0199, by a fresh code-reviewer agent.

1. MAJOR lib/taskctl-core/src/view.rs:1976-2000: adopting_task counts every closed adoption task of the plan as having adopted the release tag, and never checks that the task was closed after that release existed; an adoption of the plan's release has no tag (Adoption::of_release), so adopts_it accepts every tag of the dependency. Scenario with an extra release: beta releases v0.2.0; alpha adopts v0.2.0 and closes its adoption task; the developer approves a new task of beta and the train sends the extra release v0.2.1; for v0.2.1 View::untold lists alpha in adopted, and messages (tui/wsmux/src/server/release.rs) sends alpha adopted_text, "Your adoption task ... adopted the release and is closed, so you have nothing to do", while alpha pins v0.2.0. Before f1d7a0199 alpha received tell_text and adopted after the train. The new view test an_untold_release_lists_a_closed_adoption_task_apart_unless_the_review_sent_it_back encodes the fault: it closes a's task at 05:00 (view.rs:2981), before b's release k1 starts at 10:00, and expects a in adopted. DES-0029 "Telling the consumers of a release" states as fact that such a consumer "adopted the release already". Fix: list a closed task in adopted only when it was closed at or after the start of the release that made tag (the release_started entry of u.key), or when the consumer's pin on next names tag; otherwise list the consumer as waiting. Add view tests for a task closed before the release started and for the extra release, and state the condition in DES-0029.
2. MINOR view.rs:1997-2000: no test has a consumer with two adoption tasks of the same release; a mutant that keeps only found.first() survives. Add a test with an open and a closed task of one consumer, in both orders, that asserts the consumer is in adopting.
3. MINOR commit f1d7a01: the message names DES-0029 version 0.278, but the commit contains 0.279 after the rebase onto DT-WORKSPACE-TASK-0883. The commit is pushed and stays; check the version against the document after each rebase.
NIT DES-0029 line 6473: "receives the text above, during a train the text during a train" repeats itself; name the two texts.

Reviewer's runs: cargo test of taskctl-core passed; taskctl passed 442 tests; wsmux passed 895 and failed 2 that pass alone (a_right_press_on_a_card_of_the_board_lists_only_what_its_column_allows, a_command_answers_the_ask_it_names_and_is_told_the_answer_was_taken), unrelated timing failures. Not run: full test run, clippy, mutation check; the scenario of item 1 comes from reading the code.

Reviewed up to: c70affe859cfe4994fa60cc6e9059f68ae663053
