+++
by = "dt-office"
at = 2026-12-25T23:31:49Z
+++

Automatic review of DT-DESKTOP-TASK-0496 by dt-office, on commit b8810095 "Adopt dt-workspace v0.45.0" (7b13e213 to b8810095). A fresh code reviewer found no MAJOR and no MINOR finding, and three NITs.

The change of daemon/wfm-execd/src/project.rs is correct against workspace-core v0.45.0: Machine::load loads with OnError::Fail, so each warning it returns is a merged duplicate. The static Told record checks and inserts under one lock, so two request threads log a warning once, and it grows only with the count of distinct warning sentences, not per request. The two new tests fail when the function returns nothing, logs nothing or logs every time. The manifests and project.kdl move only the dt-workspace tag; cargo tree -d lists no dt-workspace crate twice; the double build of dt-shared v0.34.0 and v0.35.0 remains for DT-DESKTOP-TASK-0495.

NITs, no change needed for the approval: a failed Machine::load is still not logged, as before the change (project.rs:43 to 45); the commit body counts 34 crates where cargo tree -d lists 17 duplicated packages; "the quick half of the tests" is shorthand for a named run.

Checks: cargo build --locked -p wfm-execd exited 0; cargo nextest run -p wfm-execd ran 351 tests, all passed; check_changelog.py 0 errors and 0 warnings; prose-lint on the fragment printed nothing; check_commit_message.py OK. Not run: the full test run, which the member reports before closing, clippy and the mutation check.

Reviewed up to: b8810095c3553f900194b1616c95de36766b08ac
