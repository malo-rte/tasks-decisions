+++
by = "dt-office"
at = 2026-12-31T01:15:04Z
+++

Automatic review of DT-SHARED-TASK-0765 (9d03862) by the lead dt-office, with code-reviewer in a fresh agent and project-security-review. No MAJOR finding.

- The release build of the example `pinentry_in_a_release_build` contains `DT_PINENTRY_FORCE`, so the list is linked, and no `DEVTOOLS_`, `DT_SIM_` or `DT_KDL_SITE_ROOT` string. A debug build still contains `DEVTOOLS_YUBIKEY_SIM_DIR`.
- The new check fails when the name is put back: with the name restored in `PINENTRY_ENVIRONMENT`, `gui_rules.py seams` exited 1.
- The API stays compatible for a patch release: `PINENTRY_ENVIRONMENT` keeps its name and type `&[&str]`, and no other member reads the constant.
- `cargo test -p dt-cli` (debug), `pytest tools/test_gui_rules.py` (25 passed), `shellcheck tools/checks/builds.sh` and `check_commit_message.py` passed.
- Security: the variable is a folder path and no secret; the gate is `#[cfg(debug_assertions)]`, as in dt-secrets' own seams, and neither release profile turns on debug assertions.

Not run: the whole full test run of dt-shared, clippy and `./run-static-checks.sh`; dt-secrets was not built against this commit.

Two MINOR and two NIT findings go to a follow-up handoff in a later release: the tests fail under `cargo test --release`, no test plants a `DEVTOOLS_SIM_` name, and two texts and a comment do not state the debug-only variable.

Reviewed up to: 9d03862ced7fcde06ab5b06c93539e364b019a5c
