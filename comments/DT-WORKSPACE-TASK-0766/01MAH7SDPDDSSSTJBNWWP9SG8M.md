+++
by = "dt-office"
at = 2026-12-23T10:40:12Z
+++

Automatic review of DT-WORKSPACE-TASK-0766, commit 83367650, by a fresh code-reviewer agent. Disposition: send back. The pins are read from each member's project.kdl on next and compared with the newest verified release tag; no repository read runs per frame (lagging::read runs on the review worker, server/kept.rs:84 and :274); text from other repositories passes through terminal_safe_line and is cut to 40 columns; the adoption does not depend on the screen shown; REQ-0019 0.93 and DES-0029 0.271 match the indexes, and the rows of REQ-MUX-263 agree.

- MAJOR tui/wsmux/src/server/dashboard.rs:137-147 with lib/taskctl-core/src/release/lagging.rs:90-125: REQ-MUX-263 (REQ-0019:1962) requires unknown for a member whose repository cannot be read, but adoption_of returns unknown only without a repository path. lagging::read turns a missing or invalid project.kdl, or a git read over its limit, into no dependencies (line 108, unwrap_or_default), and passes over a pin whose newest release cannot be read (newest_of, line 143; lagging, line 67). So a member whose project.kdl on next does not parse, or a dependency without a verifiable tag or signers file, shows a green `current` instead of `?`, and no adoption task is planned. A pin at a commit (line 111) or a branch (line 64) also shows `current`, against MAN-0014:6050, and DES-0029:3988 states the narrower rule of the code, so DES-0029 and REQ-0019 disagree. No test covers these cases: the server test sets read.lagging by hand, and lagging.rs tests only the pure function. Add a read for wsmux that returns per member unknown or, per pin, lags, current, unknown newest release, or not a release tag; map an unreadable project file to `?`; state or show the case of a pin at a commit or a branch in MAN-0014, DES-0029 and REQ-MUX-263; add fixture tests with an invalid project.kdl, a dependency without a verifiable tag and a pin at a commit (TST-17, TST-31).
- MINOR server/dashboard.rs:400-414: lags_of sits between the doc comment of asked_of and asked_of, so its rustdoc begins with the other function's line and asked_of has none. Move line 400 back above fn asked_of.
- NIT dashboard.rs:566: the doc comment of Fit::WithoutTime omits the adoption column, which that fit also leaves out.

Ran: check_commit_message.py (exit 0), prose-lint --changed 83367650~1 (exit 0), check_requirements.py on REQ-0019 (exit 0). Not run: cargo, the tests, clippy, the full test run; the cost of lagging::read per review read was not measured.

Reviewed up to: 833676507d23c55e07e601c293fd1650a83d1c30
