+++
by = "dt-office"
at = 2026-12-23T17:29:50Z
+++

Second automatic review of DT-DESKTOP-TASK-0433, commit e15f49b, by a fresh document-reviewer agent. Disposition: send back, one MINOR finding. The earlier MINORs and NITs are fixed: the search limit (lines 308-309) matches pager.rs:85 and 447-452; "Changing the colours" (480-511) states the layers, the user path, a correct example and the bottom-line report; DT-SHARED-MAN-0005 is in "Related documents"; the anchors #moving and #changing-keys validate. The revision-history NIT is dropped: user-manual states that a manual contains no revision history.

- MINOR DT-DESKTOP-MAN-0022-devtools-preview.adoc:696: the exit code 1 row states "the suite's terminal settings could not be read (<<colours>>)". A tui.kdl layer that cannot be read is skipped with a warning on the bottom line (dt-shared v0.34.0 layered/load.rs:485-488) and the screen opens; exit 1 comes only from an installed /etc/dt/tui.default.kdl that is not valid KDL, or a layer after a strict one (screen.rs:312-334). The row also disagrees with lines 509-511. Write "the installed /etc/dt/tui.default.kdl is not valid KDL", and state in lines 509-511 that a layer that cannot be read is also reported on the bottom line.

Ran: prose-lint (nothing to fix), validate_asciidoc.py --syntax-only (passed), check_commit_message.py (passed).

Reviewed up to: 36ccfcf76622f7e7e9fb284b936dce9b8914e857
