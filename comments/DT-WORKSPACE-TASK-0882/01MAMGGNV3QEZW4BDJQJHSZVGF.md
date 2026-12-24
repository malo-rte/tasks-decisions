+++
by = "dt-office"
at = 2026-12-24T17:10:26Z
+++

Second automatic review of DT-WORKSPACE-TASK-0882, rework commit 1976ea42, by a fresh code-reviewer agent. Both findings of the first review are fixed: the scan of tools/checks/one-implementation.sh:1072-1111 now follows a chain over a closure body on lines of its own and the row at :941 fails a bound lookup (both shapes planted on a scratch tree: exit 1 with both reported; removed: exit 0), test_one_implementation.py covers both with controls, and the nine Option readers read release_file_ref, with new rows for is_none_or and is_some_and. No MAJOR finding.

1. MINOR tui/wsmux/src/plan.rs:222-226, lib/taskctl-core/src/release/plans.rs:62-66, lib/taskctl-core/src/decide/numbered.rs:604-608, tui/wsmux/src/release.rs:1275-1281, cli/taskctl/src/release/proposal.rs:271-275: five readers still read the lookup as an Option with .get(product).and_then(..) or .get(product)?, each equal to the same call on release_file_ref(product); plan.rs:225 is .get(product).and_then(Release::decided_plan)?, the chain this commit replaced in asked.rs running_plan. No row of "shared: one implementation" fails and_then or ? on the lookup (the comment at one-implementation.sh:926-937 lists only let Some..else, if let, matches! and contains_key as readers that ask whether the file exists); a planted .get(product).and_then(..) copy passed with exit 0. Fix: read these five through release_file_ref, and add a row for .get(..) followed by .and_then( or ? with its test case; if an Option reader has to stay, state in the row's comment which form and why.
NITs: one-implementation.sh:938-941 passes a lookup whose argument has parentheses (.get(product.as_str()).map_or(..), since \.get\([^)]*\) stops at the inner parenthesis), a match on the lookup, and a binding of a mapped lookup; allow balanced parentheses or state these limits in the comment. lib/taskctl-core/src/release/train.rs:1424 take_plan accepts Option<&Release> but every caller passes Some; accept &Release. Blank lines left inside blocks at cli/taskctl/src/release.rs:484, cli/taskctl/src/work.rs:95, cli/taskctl/src/release/run.rs:515 and tui/wsmux/src/server/train.rs:66. The body of 1976ea42 counts three findings where the review had two.

Reviewer's runs: pytest test_one_implementation.py: 13 passed; cargo build --workspace --bins passed; nextest of the changed modules: taskctl-core 172, taskctl 191 and wsmux 198 passed. Not run: whole suites, clippy, full test run, mutation check.

Reviewed up to: 1976ea425d5e8175369fa7eb202fbdcebedb63dc
