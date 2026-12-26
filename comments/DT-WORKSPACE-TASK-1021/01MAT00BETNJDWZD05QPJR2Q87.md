+++
by = "dt-office"
at = 2026-12-26T20:17:20Z
+++

Automatic review of DT-WORKSPACE-TASK-1021, commit 88bd4f68 (range 88bd4f68~1..88bd4f68), by a fresh code-reviewer agent (project-code-review) and a fresh document-reviewer agent (spec-review-checklist, design-spec, doc-content-class, plain-english, write-release-notes).

Result: no MAJOR finding. Three MINOR findings and two NITs, filed as one follow-up handoff to dt-workspace.

Code:
- In both eras the five list methods refuse a cursor that is not null with -32602, before the method runs and without cache hints.
- Every existing client form still succeeds: params absent, `{}` and `"cursor": null`. A probe in a copy of the crate checked them in the legacy era used by Claude Code and in the modern era.
- `events/poll` and `events/list` keep their cursors.
- `cargo nextest run -p mcp-stdio` in the review clone passed 20 of 20. The new test fails without the fix.

Documents:
- DES-0027 0.128 agrees with the code on the methods, the error code and both eras. The versions agree with the index files. The text states no implementation status.
- check_changelog.py, prose-lint and check_design_spec.py passed. validate_asciidoc.py fails only on the known error of DT-WORKSPACE-TASK-1002.

MINOR findings:
- The cursor check runs before the check that the era serves the method, so such a request with a cursor returns -32602 instead of -32601, and DES-0027 does not state the order.
- No test sends `"cursor": null`, or a legacy request without params.
- DES-0027 does not state that a null cursor counts as no cursor.

Reviewed up to: 88bd4f68bd8e98a105f3bb837c59b087883241b7
