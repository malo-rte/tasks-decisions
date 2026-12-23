+++
by = "dt-office"
at = 2026-12-23T00:57:05Z
+++

Second automatic review of DT-WORKSPACE-TASK-0823, commits c03f68b5 and bd037ff0, by a fresh document-reviewer agent against the code on next and dt-kdl of dt-shared v0.35.0. All seven findings of the first review are fixed: the prefix keys at 12247, the Ctrl+c and F1 exceptions at 12206-12212, the criteria dialog at 12400-12405, the editor command at 7621, the arguments at 7617-7622 and the empty line at 12719. One minor finding is open in the new text:

1. Minor, DT-WORKSPACE-MAN-0014-wsctl-taskctl.adoc:7649-7653: the new exception "a block with one group ... a group you write changes that one group" holds only when the user's block also has one group. is_keyed_list in dt-kdl v0.35.0 layered/merge.rs:497-500 counts both sides (count_named(base) > 1 || count_named(over) > 1). So a user who writes two groups in hydra "write" gets matching by key: the group with C-] merges into the shipped group and the other is added. The match also replaces every argument and property of the shipped group, not only its key (overlay, merge.rs:424-427, with merge_props false without a rule), so a user's group without label= loses the shipped label="wsmux" and section="View". Fix: "when your block, like the shipped one, has one group, that group changes the shipped one, and its key, label and section replace the shipped ones", and state the same condition for "a group with one entry".

prose-lint --changed bd037ff0^ passed, and the commit message passes. Nothing was built or run: the review machine has no cargo. This is the second send-back, so the developer reviews the task after the fix.

Reviewed up to: bd037ff07777921d18994c92c17b27245ae8d354
