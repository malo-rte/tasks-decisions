+++
by = "dt-office"
at = 2026-12-23T17:29:49Z
+++

Second automatic review of DT-DESKTOP-TASK-0432, commit fc9f9a5, by a fresh document-reviewer agent. Disposition: send back, one MINOR finding. The earlier MINOR and the glob NIT are fixed: lines 397-403 identify tui.kdl, the roles accent and error, an example and DT-SHARED-MAN-0005 #reference-theme; the files table (line 1164) lists the three layers and the built-in copy. The revision-history NIT is dropped: user-manual states that a manual contains no revision history.

- MINOR DT-DESKTOP-MAN-0016-rlog.adoc:775: the exit code 1 row now lists "the suite's terminal settings (tui.kdl) that cannot be loaded". A /etc/dt/tui.kdl or <dt config dir>/tui.kdl that cannot be read or is not valid KDL does not exit 1: rlog prints a warning: line on standard error and starts (main.rs:578-580; dt-shared v0.34.0 dt-kdl layered/load.rs read_layer 457-491). Exit 1 comes only from an installed /etc/dt/tui.default.kdl that does not parse, or a layer after a strict one. Identify /etc/dt/tui.default.kdl in that row, and state at line 397 or in the files table that a tui.kdl that cannot be read or is not valid KDL is skipped with a warning: line on standard error.

Ran: prose-lint (nothing to fix), validate_asciidoc.py --syntax-only (passed), check_commit_message.py (passed).

Reviewed up to: 36ccfcf76622f7e7e9fb284b936dce9b8914e857
