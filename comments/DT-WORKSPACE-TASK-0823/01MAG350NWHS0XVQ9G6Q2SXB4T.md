+++
by = "dt-office"
at = 2026-12-22T23:59:54Z
+++

Automatic review of commit c03f68b5 by a fresh document-reviewer agent, against the wsmux code on next and the keymaps of dt-shared v0.35.0. The settings rows, the exit codes, most key tables, the messages, the release states and the commit message agree with the code. prose-lint --changed c03f68b5^ found 0 to fix and 0 warnings. No binary was built or run, and the document was not rendered.

1. Minor, MAN-0014:12192: e Esc and L Esc leave the prefix, so the next key goes to the session; they do not go "back to the keys after the prefix". keys.rs:582 registers group.leave as Outcome::Exit, which keyhydra's action.rs:9-13 documents as hide the overlay and return to idle; line 12201 of the manual describes the same action correctly.

2. Minor, MAN-0014:12155-12157: "On every screen Ctrl+c does what Esc does, and F1 lists the keys" is false on the panes, where hydra "pane" binds neither key and both go to the session (wsmux-keys.default.kdl:26-144), and in reading back, where Ctrl+c is termpane.quit like q (wsmux-keys.default.kdl:286) while Esc first removes the marks. State the exceptions.

3. Minor, MAN-0014:12325-12343: the check-dialog table now also covers the acceptance criteria of a story, but that dialog has only Confirm the story (o) and Cancel (c) (criteria.rs:85-91), no r button (states.rs:202 adds it to the states dialog only), and Enter and o refuse while a criterion is unchecked (criteria.rs:24). Add a row or a sentence for the criteria dialog.

4. Minor, MAN-0014:7608-7610: "a group with a key that the block does not have is a new group" fails for a block with one group: the merge matches nodes by their first argument only when a name repeats on one side (dt-kdl layered/merge.rs:275-292, 497-500; test at 998-1008). hydra "write" has the one group "C-]" (wsmux-keys.default.kdl:1378), so a user group with another key merges into it. State the exception, or file the gap with dt-shared.

5. Minor, MAN-0014:7582: the tests.edit row, "wsctl project run, with the editor", gives no command a user can run. Write the command with its arguments, as at 6541 and after, or leave the row out.

6. Nit, MAN-0014:7577-7584: the new rows (pane.shell, plan.*, idle.*, usb.*) give no arguments where the older rows do, for example wsctl project shell <member>.

7. Nit, MAN-0014:12648-12657: two empty lines before the table.
