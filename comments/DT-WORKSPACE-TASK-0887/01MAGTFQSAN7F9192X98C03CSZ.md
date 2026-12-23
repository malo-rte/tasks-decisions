+++
by = "dt-office"
at = 2026-12-23T06:47:43Z
+++

Automatic review of DT-WORKSPACE-TASK-0887, commit 2a01893c, by a fresh code-reviewer agent with project-security-review, reading dt-kdl at the pinned v0.35.0. Disposition: send back. The new tests assert the specific refusal with line and column, and the guard tests fail when a node of a shipped default has no rule; DES-0025 0.220 matches _index.yaml and INDEX.adoc.

- MAJOR daemon/ws-netd/src/config.rs:137, lib/workspace-core/src/networks.rs:496, lib/workspace-core/src/machine.rs:478: the refusal reads only loaded.warnings, and dt-kdl notes a Duplicate warning only for nodes the merge combines (layered/load.rs:385-391). A layer with `replace` is not merged (load.rs:232-241), and a block that the merge adds whole keeps every child without a note (merge.rs:443-466); dt-kdl lists both in Loaded::duplicates (layered/mod.rs:173-179), which neither loader reads. So, derived from the code and not run: /etc/workspace/ws-netd.kdl with `replace`, `users "dev"` and `users "anna"` starts and serves only dev without a message; `(delete)limits` followed by a `limits` block with `connections 64` and `connections 8` applies 64; networks.kdl with `replace` and two `ruleset-bytes` reads the first. These are root's files of permissions and limits, which must fail closed. The doc comment of one_value (machine.rs:494-496), the changelog fragment and the new DES-0025 sentence (8582-8588, which also contradicts 8580-8582) are untrue for these cases. Also refuse each entry of loaded.duplicates whose node has a rule of one_value or one_value_block (every entry for ws-netd.kdl), reporting file, line and column through Duplicate::fault with the sentence of site_refusal; add a failing-first test for a `replace` layer with two users nodes, for `(delete)limits` with a block that repeats connections, and the `replace` case of networks.kdl; correct DES-0025 and the doc comment.
- MINOR MAN-0014:13287-13290: the ws-netd reference still states that of two `users` nodes the helper uses the empty default and serves no user; it now refuses the file, as the same paragraph states two sentences earlier. Remove the sentence and keep the advice to list every user in one users node.
- MINOR commit 2a01893c: the message states DES-0025 0.214, the commit sets 0.220, and it writes `cargo clippy --workspace --all-targets -D warnings`, which cargo does not accept without `--`. Do not amend; state the version a commit writes and copy commands as run.
- NIT lib/workspace-core/src/networks.rs:44: the timing rule covers only TIMING_SETTINGS[0]; derive the rules from every entry, as rules() in ws-netd's config.rs:63 does, or test against TIMING_SETTINGS.
- Note: backlog task DT-WORKSPACE-TASK-0917 "Refuse two users nodes in the settings of ws-netd" asks for this refusal; after the fix only its MAN-0014 part remains, which the minor finding above covers.

Ran: check_commit_message.py (exit 0), prose-lint --changed 2a01893c~1 (exit 0). Not run: cargo, the tests, clippy, the mutation check.

Reviewed up to: 2a01893c3e621a3e1faeacfdc1b75b2a6a9caeb5
