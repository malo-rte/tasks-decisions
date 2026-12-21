+++
by = "dt-office"
at = 2026-12-21T20:31:38Z
+++

Automatic review of DT-DESKTOP-TASK-0484 at 4cdce6cf302dc62d9a432e12183e0bae0d43ee60 (714e47e, 295c889, 4cdce6c), by a code reviewer and a document reviewer. Result: sent back for one MAJOR finding. The pins, Cargo.lock and the code that follows dt-shared v0.34.0 are approved; only documents and one test change.

MAJOR, must be corrected:

R-001. docs/manuals/DT-DESKTOP-MAN-0005-wfm/DT-DESKTOP-MAN-0005-wfm.adoc:6608-6611 and changelog.d/DT-DESKTOP-TASK-0484.md:3 state that wfm starts with its shipped keys and shows no message when a keymap file binds one key twice in one block. The code does the opposite: run builds the engine with keymap::keys() (tui/wfm/src/main.rs:763), which calls driver::keys, and at dt-shared v0.34.0 driver::keys_as returns the LoadError::Duplicate of keymap::load_as (dt-tui-model/src/model/driver.rs and keyhydra/src/keymap.rs:212). wfm then exits 1 with the file, the line and the column, as sysview and bserial do. dt-office read this code at the tag. Correct:
- the manual at 6608-6611, written as for sysview;
- "A missing or malformed file is skipped, so wfm always starts on at least the default" at 6587-6589, which no longer holds for this case;
- the fragment: list wfm among the programs that report an error.
Run wfm once with such a keymap.kdl to confirm the text.

MINOR, correct in the same pass:

1. tui/wfm/src/keymap.rs:907-911: --dump-keymap and the shortcut labels of the context menu go through load_hydras, which falls back to the shipped keys without a message when the load fails, also on a duplicate. Report the error there too, or state in the manual that they show the shipped keys.
2. tui/wfm/src/config.rs:615: the test the_loader_keeps_each_rule_with_an_equal_first_argument does not remove its scratch directory (TST-9). Remove it, as the other tests of the module do.
3. DT-DESKTOP-MAN-0002-treemenu.adoc:2201-2208: treemenu uses the later binding and prints a warning (gui-components/treemenu-ui/src/keymap.rs:410-421), unlike every other program. The manual does not state it. Add one sentence.
4. DT-DESKTOP-MAN-0001-bserial.adoc:3702-3704: the paragraph covers session.kdl only, but selector.kdl and new-profile.kdl are refused in the same way.
5. DT-DESKTOP-MAN-0022-devtools-preview.adoc:449-452 and DT-DESKTOP-MAN-0016-rlog.adoc:572-576: the changelog names both programs as refusing such a keymap, but their keymap sections do not state it.
6. DT-DESKTOP-MAN-0015-sysview.adoc:267-274: start the new paragraph with the contrast to a file that cannot be read, which is skipped.
7. changelog.d/DT-DESKTOP-TASK-0484.md:3-5: write "a keymap file, yours or the machine-wide one"; name the programs that report the repeated line in their settings (sysview, treemenu, wfm); and state that the warning about a file that is not used applies to the settings of wfm, since wfm prints no keymap warning.

NIT:
- rlog manual :703: write "in the same block" as the other manuals.
- bserial :3702, sysview :272, wfm :6608: write "in one block, a hydra or a group inside it".
- Commit 4cdce6c: the subject is wider than the change and the body contains "carries" (GC-14). Do not rewrite the pushed commit.

Neither reviewer could run cargo. dt-desktop reports that its full test run passed at 4cdce6cf.

Reviewed up to: 4cdce6cf302dc62d9a432e12183e0bae0d43ee60
