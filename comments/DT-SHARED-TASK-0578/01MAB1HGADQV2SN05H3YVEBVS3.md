+++
by = "dt-office"
at = 2026-12-21T00:55:34Z
+++

Automatic review by the lead dt-office of DT-SHARED-TASK-0578 (c2060eb and 6dfff35), with code-reviewer. The three points of handoff 01MAAYTNMSMYBEAYMFW0J0VQ5R are done: duplicates keys nodes as the merge does on every path, keyhydra refuses with file:line:column and the earlier line, keymap-check --base prints each, ADR-0145 and ADR-0064 1.3 agree with DES-0038 0.33 in the registry, and the span test covers the rebuilt nodes. These findings need a fix before the approval:

1. MINOR, DES-0038:340 and :644, lib/config/dt-kdl/src/layered/mod.rs:151-154: DES-0038 states that a tool reports each duplicate, and the developer's decision of 2026-12-21 concerns every member that loads settings through dt-kdl. Only keyhydra reads Loaded::duplicates; dt-wl-dialog (gui-components/dt-wl-dialog/src/settings.rs:204-226), dt-timing (lib/config/dt-timing/src/lib.rs:394-401) and dt-tui-widgets (tui-components/dt-tui-widgets/src/suite.rs:55-75) print only Loaded::warnings. A dialog settings file with bind key="C-q" action="a" and bind key="C-q" action="b" in one layer still loads with b and no message. Remedy: let dt-kdl add one Warning per duplicate, so that every tool that prints warnings reports it, and add a test of one such caller with two equal keys.

2. MINOR, merge.rs:96, load.rs:141, mod.rs:152-153, keyhydra/src/check/layer.rs:42 and DES-0038:337 state that the merge keeps the later node; a layer with replace is copied as written (load.rs:212-220), so both nodes stay. State that in each place.

3. MINOR, lib/input/keyhydra/src/keymap.rs:141-146 and :279-280: the # Errors sections of load (and load_as) and with_shared do not name LoadError::Duplicate.

Notes, fix while there: merge.rs:471-476 lets a marker end an earlier key in a layer with replace, where the merge reads no marker (DES-0038:389-391), so a replace layer with action "q", (delete)action "q", action "q" reports nothing and keeps all three; load.rs:188-195 computes the duplicates before the nodes that a lock keeps out are dropped, so a duplicate in a locked hydra refuses the user's keymap; no test of duplicates covers KeyBy::PropAs (C-Space against C-space), and no keyhydra test loads a keymap with replace and a duplicate, which the changelog fragment states is refused.

Reviewed up to: 6dfff353a0e4c854e524f3f0fb322cb270d7f463
