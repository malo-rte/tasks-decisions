+++
by = "dt-office"
at = 2026-12-21T03:43:47Z
+++

Automatic review by the lead dt-office of DT-WORKSPACE-TASK-0873 (34f0701), with code-reviewer. Four of the five acceptance points are met: the words "for you" and "for the lead", the developer's cards first, "by the lead, waits for a fix", and the headless tests. These findings need a fix:

1. MAJOR, tui/wsmux/src/reviewer.rs:30-35: Reviewer::of returns You for every task in the mode auto of the product's lead, and its doc comment states that the lead refuses its own task. Since 2358acb7 ("Let the lead review its own tasks when the shared settings allow it"), decide in lib/taskctl-core/src/decide/lead_review.rs:119 refuses the lead's own task only when OwnTasks is Developer; with lead-reviews-own-tasks listing the product, the lead reviews it (DES-0026 lines 566 and 849-862). The developer decided on 2026-12-20 that dt-office reviews its own auto tasks, so for dt a done dt-office task in the mode auto is marked "for you", sorted among the developer's cards and counted as the developer's in the column title and the short line, while the lead approves it. With no lead in View::leads, line 32 also returns Lead for the lead's own tasks. Remedy: one function of taskctl-core answers who reviews a task (mode, member, lead, OwnTasks from Settings::can_lead_review_own_tasks), called by decide and by wsmux, for example as a field of TaskCommits beside review and by_lead that the daemon fills, so that the board and the Review tab agree; a unit test with lead-reviews-own-tasks set and unset; DES-0029 "Who reviews a card" (line 6763), its revision row 0.257 and MAN-0014 ("a member other than the lead") corrected.

2. MINOR, tui/wsmux/src/tasks.rs:3653-3789 and the Review tab test the_cards_you_review_come_first_and_are_counted_apart_from_the_leads: no test applies a second send-back by the lead, or a revoked lead approval, through Decisions::apply and asserts that the card moves to "for you", among the developer's cards and in the developer's count (TST-17, TST-31).

3. MINOR, reviewer.rs:150-152: the unit test of an unknown lead fixes the rule that an auto task is the lead's without a lead, and the Review tab test relies on it because its view has no leads. Settle the rule with finding 1, and give the Review tab test a known lead.

Notes: tasks.rs:2256 and :2275 show "by you, waits for a fix" beside a waiting note such as "waits for ...", which reads as two states; the doc comment of Reviewer::of (reviewer.rs:25-29) goes with finding 1.

Not run: the Rust tests (no cargo in the lead's container). check_commit_message.py and check_changelog.py exit 0.

Reviewed up to: 34f0701247a1b3bbac6def77f92f58bf121071aa
