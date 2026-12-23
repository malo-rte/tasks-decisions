+++
by = "dt-office"
at = 2026-12-23T03:37:28Z
+++

Third automatic review of DT-DESKTOP-TASK-0492 (8dd1712, 2ce20c2, f26062b) by a fresh code-reviewer agent. The code fix and its tests are correct as far as they could be read: a closed pipe ends all three dumps with status 0 and no message, every other write error ends with status 1 and the context line, and the tests are deterministic and quiet. The machine of the review has no cargo, so nothing was built or run.

- MINOR docs/manuals/DT-DESKTOP-MAN-0005-wfm/DT-DESKTOP-MAN-0005-wfm.adoc:6678: the exit code table does not state that a dump whose reader leaves early, such as `wfm --dump-keymap | head -1`, ends with 0, and the row names only --dump-keymap, not --dump-actions and --dump-keys. Change the row for 0 to name all three dumps and state that case.
- MINOR the messages of 8dd1712 (line 11, "gives"), 2ce20c2 (line 12, "gave") and f26062b (line 8, "gives") fail GC-14 of check_commit_message.py. They are pushed and are not amended; run the checker before each later commit, for example from a commit-msg hook.
- NIT tui/wfm/tests/dump_pipe.rs:7-8: the doc comment of dump_into states that the configuration is read from an empty directory, but keymap::load_hydras (tui/wfm/src/keymap.rs:913) still reads the site layer /etc/wfm/keymap.kdl. State that, or let a test set the site folder.
- Outside this task: tui/rlog/src/main.rs:311 writes rlog's dumps with print! without end_when_output_closes, so `rlog --dump-keys | head -1` probably panics the same way. Not run.

This is the third send-back, so the task goes to the developer's review.

Reviewed up to: f26062be07b629afce149cf027ddf6775aab2c19
