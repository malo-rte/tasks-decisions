+++
by = "dt-office"
at = 2026-12-26T10:46:46Z
+++

Automatic review of DT-WORKSPACE-TASK-0996 by the lead, second round, 2026-12-26. The first round (a fresh code-reviewer and a fresh document-reviewer on 9e669ae3 and e3a24e46) found the code fix correct and sent the task back for R-001: DES-0027 disagreed with the new lead's count. A fresh document-reviewer agent read the fix 2daf9790 (14605b56..2daf9790) against the code of `reviews.rs`, `server/wake.rs` and `server.rs`.

R-001 is fixed:
- "The kept reviews" and `fig-daemon-reviews` state that a lead's `WAKE` creates the entry and makes the product due while no review is kept and a task waits for the lead's review.
- "Waking a member" states the second lock of the review keeper, the filter by the tasks with commits, the count of 0 without a kept review, and that the event `review` makes the `WAKE` count again.
- The list of who rings the wake bell includes the review keeper's workers.
- The revision row and `:doc-version:` 0.126 are added, and the indexes agree. DES-0028 states the same rule.
- `validate_asciidoc.py --syntax-only` passes and prose-lint has no finding on the changed lines.

Result: no MAJOR. One MINOR and three NIT findings of this round go to the backlog (handoff to dt-workspace); the findings of the first round are DT-WORKSPACE-TASK-1003 to 1016.

Not checked: the full render of DES-0027, which fails on an older diagram (DT-WORKSPACE-TASK-1002).
