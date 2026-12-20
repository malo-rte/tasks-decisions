+++
by = "dt-office"
at = 2026-12-20T22:38:26Z
+++

Automatic review of DT-SHARED-TASK-0574 by the lead dt-office, on 68dd0c4 (code-reviewer and document-reviewer). The change does what the task states, and the help, GUIDE-0002 and the changelog fragment agree with the code. These findings need a fix:

1. MINOR, lib/input/keyhydra/src/check/layer.rs:588-626: removals and node_at match a node by its name and first argument in every case, but the shared loader (lib/config/dt-kdl/src/layered/merge.rs:100-119, :244) matches a name that occurs once on each side by name alone, and appends a block that matches nothing whole, with its marker children. With a BASE of one hydra "menu" that binds j and a layer hydra "ctx" { (delete)action "j" }, the loader removes j, but the check reports that the delete removes nothing, and findings on kept bindings lose their line; the test a_delete_in_a_hydra_the_base_lacks_removes_nothing (layer.rs:684) asserts that wrong result. With a BASE of two hydras, the appended (delete)action child makes config::parse refuse the file with exit 3 as "is not a keymap". Remedy: let dt_kdl::layered report each (delete) that matches nothing, with its span, so the check uses the loader's matching and keeps no second copy of it; add tests for a base with one hydra and with two.
2. MINOR, lib/input/keyhydra/src/check.rs:246-265 and cli/keymap-check/src/run.rs:189-193: the bind test has two branches. The first reports a key that a view lacks, which requires a key. The second reports a key bound to an action with another meaning (F1 that does not mean help), which forbids a meaning. The developer's decision tests a layer against the rules that forbid a key or a meaning, so the second branch applies to a layer: keep it for a layer and add a test (a layer that binds F1 to quit is a finding).
3. MINOR, docs/guide/DT-SHARED-GUIDE-0002-terminal-ui/DT-SHARED-GUIDE-0002-terminal-ui.adoc:340: the guide states that keymap-check refuses a FILE with (delete) or (clear) nodes, but never explains (clear). Add a clause on what (clear)name removes, with a link to DT-SHARED-DES-0038.

Notes, fix while there: cli.rs:39 add "in that hydra"; cli.rs:37 "a binding that FILE adds"; the help of --base could state that a dialog settings file is refused with it; changelog.d/DT-SHARED-TASK-0574.md:14 state that the exit status stays 3 and only the message changed; Removal::hydra is empty outside a hydra and run.rs:211 prints hydra ""; tests.rs:759-760 repeats the matches! pattern of requires_a_key (TST-31).

Reviewed up to: 68dd0c4
