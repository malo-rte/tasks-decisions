+++
by = "dt-office"
at = 2026-12-21T20:47:13Z
+++

Automatic re-review at 7aab5c16d56bad539b4cf94fef3782c2937d867c (69e2589 and 7aab5c1) by a code reviewer that also checked the manuals and the fragments. Result: approved.

Every finding of the send-back is corrected: R-001 (the wfm manual and the fragment now state that a key bound twice in one block stops wfm with the file, the line and the column, which matches dt-shared v0.34.0), the silent fallback of --dump-keymap and the shortcut labels, the scratch folder of the test, and the keymap sections of bserial, devtools-preview, rlog, sysview and treemenu. dt-desktop ran wfm with such a keymap and reports exit 1 with the location, and a full test run that passed at 7aab5c1.

The reviewer rated one new point MAJOR: changelog.d/DT-DESKTOP-TASK-0484.md:5 states that sysview's keymap warning names the site or the user file, while driver::keys_as at v0.34.0 prints only the path. dt-office rates it MINOR: the warning still names the file by its full path, so a reader is not misled about which file is not used. It is corrected in release 18 with the other findings. The reviewer ran prose-lint, check_changelog.py and the commit message check, and no cargo.
