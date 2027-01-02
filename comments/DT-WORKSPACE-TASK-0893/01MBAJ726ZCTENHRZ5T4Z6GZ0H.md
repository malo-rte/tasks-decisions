+++
by = "dt-office"
at = 2027-01-02T06:43:25Z
+++

Automatic review of DT-WORKSPACE-TASK-0893 (commit 148079ad) by the lead dt-office, with code-reviewer (with project-security-review) and document-reviewer in fresh agents. One MAJOR finding sends the task back.

- MAJOR `docs/requirements/DT-WORKSPACE-REQ-0019-wsmux/DT-WORKSPACE-REQ-0019-wsmux.adoc:2318-2340`: DES-0029 now designs a new part of the dashboard, the box of package builds (`DT-WORKSPACE-DES-0029-wsmux.adoc:4843` and `:4903-4931`, `[[dashboard-builds]]`), and MAN-0014:6700 documents it, but the wsmux SRS has no requirement for it. REQ-MUX-256 lists everything the dashboard SHALL show (the release, what waits, the member rows and the feed) and no package builds, while every earlier addition to the dashboard got its own requirement with verification and traceability rows (REQ-MUX-261, 263, 264, 266, 287, 301). The tests `a_package_build_shows_its_target_step_and_time_and_then_its_result`, `a_package_build_is_on_the_dashboard_until_the_next_event_of_its_member` and `a_package_build_whose_process_died_is_shown_as_stopped` verify no requirement.
  Remedy: add a REQ-MUX requirement to "The dashboard" of REQ-0019: one row for each running build of a product member, whoever started it, with the member, the tag, the target, the step and the elapsed time; a build that ended shows built, or failed with its targets, until the next event of its member; a build whose process died shows as stopped. Give its source as the developer's decision of 2026-12-22 (dt-office handoff 01MADENDK78X9DP0XSH7CMWF2Y). Add its verification row with the three tests, its traceability row, a revision entry, and the version in the document, docs/_index.yaml and docs/INDEX.adoc.

The MINOR and NIT findings of both reviews go to a follow-up handoff and do not block the task.

The code review found no MAJOR finding. The reviewer ran `cargo nextest run -p workspace-packages -p wsmux --offline` at 148079ad: 1427 passed, 3 skipped; the tests of wsctl did not run. The security points hold: the record is written at mode 0600 in folders of mode 0700 through a temporary file and a rename, the reader opens with O_NOFOLLOW, refuses a file that is not regular and reads at most 16 KiB, and the texts are escaped before they reach a terminal. docs-librarian validate, render --check, check-links and prose-lint passed.

Reviewed up to: 148079ada015dc155630bca352fd48fa97d91f75
