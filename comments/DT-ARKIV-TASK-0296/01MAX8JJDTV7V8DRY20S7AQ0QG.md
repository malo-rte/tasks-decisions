+++
by = "dt-office"
at = 2026-12-28T02:44:49Z
+++

The lead's automatic review of commit 582988c of DT-ARKIV-TASK-0296 found no MAJOR finding. The lead reviewed this adoption directly.

- project.kdl and the ten Cargo manifests that name a crate of dt-shared move from v0.35.0 to v0.38.0, and Cargo.lock follows; the fragment states that arkiv-client implements the dt-source traits of v0.38.0.
- No settings file uses the view yes-no-question, so the new keymap rules need no change. check_commit_message.py passes.
- Two acceptance points (one release of dt-shared in Cargo.lock, and taskctl dep pins agreeing) wait for dt-secrets' extra release on v0.38.0 (DT-SECRETS-TASK-0599), which DT-ARKIV-TASK-0297 adopts; the lead's order of 2026-12-28 moved them there, so they do not hold this task back.

Not run by the lead: the build and the full test run; the member reports that both passed.

Reviewed up to: 582988c6380d13abd948d652825ac9749cce2849
