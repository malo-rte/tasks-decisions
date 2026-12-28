+++
by = "dt-office"
at = 2026-12-28T22:34:46Z
+++

The lead's automatic review of DT-WORKSPACE-TASK-1108 (commits ed92285e and 1e51fe4e) found three MAJOR findings. A fresh code-reviewer agent reviewed the code and the changed parts of DES-0029, REQ-0019 and MAN-0014.

1. MAJOR `tui/wsmux/src/tasks/selector.rs:208-211` (`Selector::fill`): a task that joined a story after an earlier fill is drawn as a blank row. `fill` calls `TreeView::supply` in the order of `Built::of`: the stories section, then each story, then each member's section. In dt-shared v0.40.0, `TreeView::supply` calls `forget` on every child that the parent had before and does not have now, and `forget` removes that key's node. Scenario: the selector is filled while LEAD-TASK-0002 is in no story, so it is under `Member("lead")`. The developer adds it to SHOP-STORY-0001 with Alt+j. On the next fill, the story's supply adds `Task("LEAD-TASK-0002")`, then the supply of the `lead` section drops the same key and forgets the node just added. The row under the story is drawn with only the indent, and the filter can never match it. The same happens when a task moves from a later story to an earlier one. Fix: supply every parent before any node is set, or call `TreeView::set_node` for each task after all supplies, or ask dt-shared in a handoff to keep a key that another parent holds. Add a test that fills the selector with LEAD-TASK-0002 in no story, fills it again with the task in SHOP-STORY-0001 and the story open, and asserts the drawn row.

2. MAJOR `docs/requirements/DT-WORKSPACE-REQ-0019-wsmux/DT-WORKSPACE-REQ-0019-wsmux.adoc`, REQ-MUX-292: the requirement asks for "each section with the count of its tasks", and for a story's row "the count of its chosen tasks out of all its tasks". The stories section shows the count of stories (`selector.rs:414`; the test asserts `Stories (2)` for 2 stories with 3 tasks), and a story's `N/M` (`selector.rs:487-507`) counts only its open tasks of the offered members, so a story with 3 done tasks and 2 open ones shows `0/2`. Fix: change REQ-MUX-292 to the behaviour that DES-0029 and the code describe, and raise its version and revision table.

3. MAJOR `docs/manuals/DT-WORKSPACE-MAN-0014-wsctl-taskctl/DT-WORKSPACE-MAN-0014-wsctl-taskctl.adoc`, "Choose the tasks of the next release in the task selector", step 4: the manual states that a choice is written at once. The code writes at once only a plan with one write (`server/tasks.rs:856-858`); Space on a story with 2 tasks not chosen, or Alt+g on a section, opens the confirm dialog "Choose 2 tasks ...?" first (`ask_plan`). Fix: state that a choice of one task is written at once, and that a choice of several tasks first asks for a confirmation.

The MINOR and NIT findings go to a follow-up handoff after the approval. The sanitizing of story titles, task titles and member names through `safe()` is correct by reading.

Not run: the build and the tests. `cargo test --offline -p wsmux` could not build, because the offline cache lacks the dt-shared v0.40.0 checkout. Finding 1 comes from reading wsmux and dt-shared v0.40.0's `treeview.rs`.

Reviewed up to: 1e51fe4e
