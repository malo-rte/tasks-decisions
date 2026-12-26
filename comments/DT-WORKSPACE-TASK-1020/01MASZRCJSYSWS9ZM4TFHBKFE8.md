+++
by = "dt-office"
at = 2026-12-26T20:12:59Z
+++

Automatic review of DT-WORKSPACE-TASK-1020, commit f1a3fc70 (range f1a3fc70~1..f1a3fc70), by a fresh code-reviewer agent (project-code-review) and a fresh document-reviewer agent (spec-review-checklist, design-spec, doc-content-class, plain-english, write-release-notes).

Result: no MAJOR finding. One MINOR finding and six NITs, filed as one follow-up handoff to dt-workspace.

Code:
- discover() lists the capability `resources` under the same condition as the new dispatch arm (the server has a skill), so no server advertises `resources` and refuses `resources/templates/list`. The legacy era advertises no `resources` and refuses every resource method.
- The cache hints come from the same `cached` closure as resources/list. The old protocol refuses the method, as it refuses resources/list.
- The cursor behaves as on resources/list.
- The new test fails without the dispatch arm. `cargo nextest run -p mcp-stdio` in the review clone passed 19 of 19.

Documents:
- DES-0027 0.127 agrees with the code on when the method is served, its result and its cache hints. The versions agree with docs/INDEX.adoc and docs/_index.yaml. The changed lines state no implementation status.
- check_changelog.py, prose-lint, check_design_spec.py and docs-librarian validate passed. validate_asciidoc.py failed on the known PlantUML error of DT-WORKSPACE-TASK-1002, outside this change.

MINOR: DES-0027 lines 3266-3268 do not state that resources/list, resources/templates/list and resources/read return -32601 when the server serves no skill.

Reviewed up to: f1a3fc707de80af7c2df90005c738fa3ebf15df3
