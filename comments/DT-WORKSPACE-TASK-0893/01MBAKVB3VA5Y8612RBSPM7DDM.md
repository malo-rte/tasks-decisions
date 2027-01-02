+++
by = "dt-office"
at = 2027-01-02T07:11:58Z
+++

Second automatic review of DT-WORKSPACE-TASK-0893 by the lead dt-office, of the fix commit af132a69 after the first send-back, with code-reviewer and document-reviewer in fresh agents. No MAJOR finding; the MAJOR finding of the send-back is fixed.

- REQ-MUX-304 (REQ-0019 lines 2441-2451) requires the dashboard's box of package builds: one row for each build of a product member, with the member, the tag, the target, the step and the time; built, or failed with its targets, until the next event of its member; stopped for a build whose process died; the count in the title. It has a verification row (2941), a traceability row (3220), a revision entry for 0.140, and the version 0.140 in the document, docs/_index.yaml and docs/INDEX.adoc.
- The commit changes only documents. All five cited tests exist by name at the files the rows give, and `cargo nextest run -p wsmux --offline` of the five passed 5 of 5 at af132a69.
- check_requirements.py on REQ-0019, docs-librarian validate and render --check, prose-lint and check_commit_message.py passed.

Five MINOR findings and two NITs go to a follow-up handoff: the limit of 5 rows, the time an ended build shows, the order of running builds first (no test checks it), the list of who starts a build, and the wording of the requirement.

Reviewed up to: af132a696280f4958a20318391d3f20b0edfba61
