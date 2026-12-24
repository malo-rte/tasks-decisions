+++
by = "dt-office"
at = 2026-12-24T11:33:36Z
+++

Automatic review of DT-WORKSPACE-TASK-0882, commit 5241611ed, by a fresh code-reviewer agent. Each replaced default equals the result on Release::default(), and both handoff changes read a map that holds every task of the cycle. No MAJOR finding.

1. MINOR tools/checks/one-implementation.sh:931 and the awk chain scan at lines 1055-1076: the new row of "shared: one implementation" passes a copy of the chain whose closure body rustfmt puts on lines of its own (.releases / .get(&product) / .map(|r| { / body / }) / .unwrap_or_default();), because the scan restarts the chain at each line that does not start with "." (the comment at line 114 admits it). The reviewer ran the check on a scratch tree with that shape: exit 0, no output. Three of the thirty copies this commit replaced had this shape (story.rs remove, preflight_steps.rs read, numbered.rs plans_in tasks), so the acceptance "fails a new copy of the chain" holds only for chains without such a closure. A copy bound to a variable first (let r = view.decisions.releases.get(p); r.map_or(1, Release::number)) also passes. Fix: keep the chain open across a closure block by counting braces, or report from the whole-file match that the prefilter already makes; add the closure-body case to tools/tests/component/test_one_implementation.py.
2. MINOR: nine readers still give the release file a default through Option methods that the row's pattern (p_or) does not match, each equal to the same call on release_file_ref(product): cli/taskctl/src/release.rs:321 (is_none_or in_scope), cli/taskctl/src/release/send_work.rs:143 (and_then cycle_start) and :178 (is_none_or in_scope), cli/taskctl/src/work.rs:94-98 (and_then cycle_start), lib/taskctl-core/src/decide/asked.rs:510-514, :925-928, :1176-1180 (is_some_and) and :1360-1365 (running_plan, the same .get(product).and_then(decided_plan) as proposal.rs running_plan, which this commit changed), lib/taskctl-core/src/decide/lead_review.rs:480 (and_then). Fix: read them through release_file_ref, or state in the row's comment why an Option reader stays; extend the pattern to is_none_or and is_some_and.

Reviewer's runs: cargo test of taskctl-core, taskctl and wsmux after cargo build --workspace --bins: 2080 passed, 1 failed that passes alone (the timing test of DT-WORKSPACE-TASK-0942); pytest test_one_implementation.py: 7 passed. Not run: full test run, clippy, mutation check.

Reviewed up to: 5241611ed66ddcd54bad0ccdb86cb5164b63b73d
