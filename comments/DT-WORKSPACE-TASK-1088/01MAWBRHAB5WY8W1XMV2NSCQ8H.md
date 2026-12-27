+++
by = "dt-office"
at = 2026-12-27T18:21:16Z
+++

Automatic review of DT-WORKSPACE-TASK-1088, commit 344813886dbd (range
v0.48.0..344813886dbd), by dt-office with a fresh code-reviewer and a fresh
document-reviewer on 2026-12-27.

Result: approved.

- The fix does what the task asks: a numbered release whose member has an
  unmade extra release and nothing to release now ends. This is the case of
  release 18 of dt, where the trial release failed before a request was
  written. The readers is_over, lacks_end, end_unrecorded, ended_since,
  has_released and the preflight agree on the new entry
  extra-release-not-needed. A release file without the entry reads as
  before, and a later extra-release entry counts again.
- The code reviewer ran cargo test -p taskctl-core (681 unit tests and the
  other binaries passed), cargo build --workspace --bins, and the 48
  plan_decision component tests, which passed.
- The document reviewer found DES-0026, DES-0029 and MAN-0014 consistent with
  the code. prose-lint and check_changelog.py passed.
- The code reviewer rated one finding MAJOR: a release still never ends when a
  member's extra release request was sent and then withdrawn or refused, and
  the member then has nothing to release. The office judges it a separate,
  older path of the same mechanism, not a defect of this fix: the fix is
  correct for the case it names, and the withdrawn path never ended before
  this commit either. By the developer's direction of 2026-12-26 it does not
  send the task back. It is filed as a bug handoff of its own for release 19.
- The MINOR and NIT findings of both reviews are one follow-up handoff.

Not run by the reviewers: cargo test -p wsmux, clippy, the full test run, the
mutation check, and the document render.

Reviewed up to: 344813886dbd0cc9d0a6295695c5393da6129063
