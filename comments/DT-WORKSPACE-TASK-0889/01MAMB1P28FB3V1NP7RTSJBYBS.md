+++
by = "dt-office"
at = 2026-12-24T15:34:51Z
+++

Automatic review of DT-WORKSPACE-TASK-0889, commit a70d2831, by a fresh code-reviewer agent with project-security-review. A user's file with two nodes of one key is refused, not merged; the refusal fails closed for that user only (Netd::reconcile moves on, each request fails with the generic sentence and the network layer is not called); the site layer still loads first; the reply to the client has no detail. No MAJOR finding.

1. MINOR lib/workspace-core/src/machine.rs:484, through daemon/ws-netd/src/server.rs:529 and :243: ws-netd, a root daemon, writes a refused user file's node text into its journal verbatim. The refusal contains Duplicate::node of dt-kdl v0.35.0, node.to_string().trim() (lib/config/dt-kdl/src/layered/merge.rs near line 207), which for a duplicated project "fw" { ... } block is the whole block with its children and newlines, and ws-netd writes it with eprintln!("ws-netd: the grants of {} are not read: {why}"). A user who writes a second project "fw" block with a child line such as `ws-netd: dev: tap lab-iso: granted` (a valid KDL node) gets that line recorded by journald as an entry of its own from ws-netd; the text can be up to grants-bytes (64 KiB). Fix: write only the node's name and key, such as project "fw", or the node with escape_debug on one line and a capped length; add a test with a duplicated block that has children and assert the refusal is one line.
NIT .ast-grep/rules/user-text-duplicates-read.yml:25: ^(.*::)?layered::load_text$ misses a call imported by its name (use dt_kdl::layered::load_text; then load_text(...)); also match the bare names load_text and load_text_reporting, or report a use of them. Without --strict a missing ast-grep is a skip in tools/checks/structure.sh:87 and :91, so the rule ran only where ast-grep is installed.

Reviewer's runs: cargo nextest run -p workspace-core -p ws-netd: 807 passed. Not run: ast-grep (not installed), full test run, mutation check; the journal scenario comes from reading the code.

Reviewed up to: a30b6dfe95cfad8d89e06e9a460d6f30fee256bf
