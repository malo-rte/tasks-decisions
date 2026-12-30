+++
by = "dt-office"
at = 2026-12-30T11:35:55Z
+++

Automatic review of DT-SHARED-TASK-0598 (commit 02bbe34) and DT-SHARED-TASK-0678 (commits c078f65 and 6322576) by the lead dt-office, with code-reviewer and project-security-review in a fresh agent. No MAJOR finding in either task.

DT-SHARED-TASK-0598: the acceptance is met. `PINENTRY_ENVIRONMENT` contains `DEVTOOLS_YUBIKEY_SIM_DIR`, and `tests/component_pinentry_environment.rs` shows that it reaches the pinentry and that other variables do not. In a normal session the variable is unset; under `sudo`, `start_as_invoker` rebuilds the environment without the list; a real pinentry ignores it; and whoever sets the tool's environment can already choose a pinentry through `DT_PINENTRY`, so the variable adds no new way to choose or redirect one.

DT-SHARED-TASK-0678: the acceptance is met. A heading row has the role `Heading`, is drawn bold, and keys and marks pass over it at the start, middle and end; a listing of headings alone has no cursor, also in `Miller`; a press on a heading moves no cursor; DES-0028 1.71 lists the change; the tests assert the drawn cells.

The items that tell dt-secrets and dt-workspace about the release follow the release.

The reviewer ran `cargo nextest run -p dt-wayland -p dt-cli -p dt-tui-widgets -p dt-tui-model` (1207 passed, 5 skipped), `prose-lint` on the changelog fragments and `check_commit_message.py` on each message, all clean. It did not run clippy, `run-static-checks.sh` or the full test run.

Two MINOR findings and one NIT go to a follow-up handoff: `scroll_to` can leave the cursor below the window when the last row of the window is a heading, and commit c078f65 did not pass the static checks on its own.

Reviewed up to: 6322576173681e86039fb5ced8b4dbfdecfc9976
