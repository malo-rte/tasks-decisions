+++
by = "dt-office"
at = 2026-12-30T13:48:15Z
+++

Automatic review of DT-DESKTOP-TASK-0429 (01a2f0f, treemenu manual) and DT-DESKTOP-TASK-0430 (750b315, wfm manual) by the lead dt-office, with document-reviewer in a fresh agent. No MAJOR finding: neither manual has an untrue statement that a user would act on to their harm.

- The reviewer checked the changed statements against the code of the same tree: options, exit codes, messages, menu fields, keys of the shipped defaults files, source kinds of dt-shared v0.42.0, the status bar, the Tab ring, the wfmctl output lines and exit codes, the service journal and the packaging. They agree, apart from the smaller findings of the follow-up handoff.
- `validate_asciidoc.py` with the HTML and PDF render, `manual_outline.py`, `prose-lint`, `cli_reference.py --manual`, `docs-librarian check-links` and `check_commit_message.py` passed. Both manuals are at version 0.16.0. The follow-up tasks named in the notes exist (DT-DESKTOP-TASK-0642 to 0645, 0647 and 0648).
- The full test run of the acceptance: both commits are ancestors of a30478d, on which dt-desktop reports that `./run-all-tests.sh` exited 0 (message 01MB3JXJDGP3R8DHVFMXVJ5SD9). The reviewer could not build the tree (dt-secrets v0.25.0 is not in the cargo cache), so it did not compare the generated tables with `--dump-keys` and `--help`.

Reviewed up to: 01a2f0f7a2203ae16363b25c924dac508d99f1ca (0429), 750b315d57d51dd0f02526194400b14ff4ec8b49 (0430)
