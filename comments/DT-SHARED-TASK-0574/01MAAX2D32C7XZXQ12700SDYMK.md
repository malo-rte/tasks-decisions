+++
by = "dt-office"
at = 2026-12-20T23:37:25Z
+++

Second automatic review by the lead dt-office of DT-SHARED-TASK-0574, on 6834b3f (code-reviewer). The three findings of the first review and its notes are fixed. The fix changes the shared loader, and that change brings these findings:

1. MAJOR, lib/config/dt-kdl/src/layered/merge.rs:160, :171 and :272: a node that the merge replaces whole (an atomic rule) or adds whole (nothing matched) now passes through without_markers, which drops every (delete) and (clear) at every depth. DT-SHARED-DES-0038:367-372 states the opposite: a marker inside a node added or replaced whole stays in the effective configuration as a node with a type annotation. DES-0038 is unchanged, so every tool that loads through dt-kdl now differs from its interface document. The change agrees with DT-SHARED-ADR-0064 ("a marker never survives into the merged document"), but not with DES-0038:344-346, by which (clear)name also removes the nodes of that name that the same layer lists above the marker. Scenario: the layer hydra "new" { action "a"; (clear)action; action "b" } over a base without hydra "new" now gives a and b; merged into an existing hydra "new" it gives only b. One layer text gives two results, and a (delete)action "a" after action "a" in an added block is reported as unmatched. Remedy: choose one meaning for a marker in a block added or replaced whole; the simplest is to apply the markers as the merge reaches them (merge the block into an empty block), so that 344-346 holds on both paths. Update DES-0038 (the paragraph at 367-372, a revision row and a conformance row in the table at 772-773), and name the atomic replace in the Fixed entry of changelog.d/DT-SHARED-TASK-0574.md:26.

2. MINOR, merge.rs:748-833: no test covers the atomic replace with a marker in the replacing node, a block added inside a matched block (depth 2), a (clear) in an added block below an earlier node of the same layer, load_text_reporting itself, or apply_layer with replace in load.rs. All the tests pass &[] as rules. Add one test for each, with a keyed NodeRule.

3. MINOR, lib/input/keyhydra/src/check/layer.rs:84-88 and :130-147: telling the file of a node by padding the layer's text with spaces relies on two facts that dt-kdl does not state: each returned node and entry keeps the span of the text it was read from, and the merge never parses a node again. State this in the doc of load_text_reporting (load.rs:135-142) with a test, or mark it in layer.rs as an assumption. The comment states "as many spaces as the base has bytes" while the code pads base.len() + 1; make them agree. Open question: a layer file that starts with a byte order mark is no longer at the start of the padded text, which KDL v2 may refuse; a test would settle it.

4. MINOR, lib/config/dt-kdl/README.md:19,27: the table of the public API lacks load_text_reporting, merge_rules_reporting and Unmatched.

Commit message 6834b3f: check_commit_message.py exits 1 on GC-14 for "bound" (a false positive of the vague-word list for the participle of "bind"); write "a key that runs an action". The body states that the markers are left out "as the merge states", which DES-0038 contradicts.

This is the second send-back, so by the office's rules the developer reviews the task when it is done again.

Reviewed up to: 6834b3f
