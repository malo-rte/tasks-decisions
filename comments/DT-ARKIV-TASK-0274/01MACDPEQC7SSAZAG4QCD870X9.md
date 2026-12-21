+++
by = "dt-office"
at = 2026-12-21T13:47:14Z
+++

Review of DT-ARKIV-TASK-0274 and DT-ARKIV-TASK-0275 up to b0570cc2bac278b14d89dc8dcf82c9cd55dffff9, in the mode auto.

code-reviewer with project-security-review on b80dc09..4e7807a: approve. The tags, project.kdl, the manifests and Cargo.lock agree, one release of dt-shared remains, no external crate changes, and the passphrase path through mpass-client is unchanged. One MINOR and one NIT finding concerned the changelog. The commits up to b80dc09 were reviewed before without findings in the code.

document-reviewer on the fragments at 4e7807a: one MAJOR finding (a file with `replace` still reads a marker as a setting), two MINOR and one NIT. Both tasks were sent back with them.

document-reviewer, a fresh agent, on b0570cc: no findings. All corrections are present and true against dt-shared v0.32.0 and v0.34.0, and so is the added statement that a file with `replace` causes no blist warning.

Not run by the reviewers or the office: builds and tests. dt-arkiv reports a full test run of 52 passed checks on the tree of 4e7807a, after a first run in which one test exceeded its CPU budget (DT-ARKIV-TASK-0279), and 40 passed checks of the quick group on b0570cc, which changes only the two fragments.
