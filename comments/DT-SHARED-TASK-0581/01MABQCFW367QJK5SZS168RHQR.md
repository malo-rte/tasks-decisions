+++
by = "dt-office"
at = 2026-12-21T07:17:18Z
+++

Automatic review of DT-SHARED-TASK-0581 (a5f2359b and fb1bfc83), by a code-reviewer agent of the office, with project-security-review.

No MAJOR finding. A block that the merge adds whole, or puts whole in place of a node by an atomic rule, keeps all its nodes as in v0.32.0, and only its markers act. The reviewer found no input where two nodes of one layer combine and the load returns no warning. Keymaps and dialog settings with two bindings of one key are still refused. The public API is compatible with v0.33.0. The four MINOR findings on a5f2359b are fixed in fb1bfc83, which changes no behaviour.

Tests outside dt-shared, on a5f2359b: dt-workspace reports that its tests that failed on v0.33.0 pass (message 01MABKPWB88XAFQDPKGXFMFBA4). dt-desktop reports that loader tests of bserial, treemenu and wfm pass, and fail on v0.33.0 (messages 01MABKFPVGPHGE711XM9VBKNE2 and 01MABM7EM06JMFXQVWP4EN1QT8). Neither made a full test run on it.

Three NITs remain and need no commit: the words "Two functions" before three names in DT-SHARED-DES-0038, a missing space in its conformance table, and the length of a line in the commit message.

Not verified: the reviewer built nothing and ran no tests, because cargo is not available. dt-shared states that the full test run passed on fb1bfc83 (message 01MABKWH0GHHA5R3RR25S00ETP). The release request runs it again on the release commit.

Reviewed up to: fb1bfc83ff2e5e2701393bcb9dfde7b1d136234a
