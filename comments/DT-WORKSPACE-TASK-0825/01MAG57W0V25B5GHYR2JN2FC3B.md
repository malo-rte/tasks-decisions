+++
by = "dt-office"
at = 2026-12-23T00:36:25Z
+++

First automatic review of DT-WORKSPACE-TASK-0825, commit 4b5d5518, by a fresh document-reviewer agent against the code on next. One minor finding and three nits in DT-WORKSPACE-MAN-0014-wsctl-taskctl.adoc:

1. Minor, 13117-13119 (workspace-mcp request-step): "--reason ... is required with stopped. With another state, the daemon refuses the report, and the command exits 1" reads as if every report with started or ended is refused. The daemon refuses only a report that sets a reason with another state (protocol/workspaced-proto/src/request.rs:338-341), and the --help text of cli/workspace-mcp/src/cli.rs states "required with --state stopped and not allowed otherwise". Fix: "With another state, the daemon refuses a report that sets --reason, and the command exits 1."
2. Nit, 12982 (timing catches-up): the row does not state what happens when the time passes; workspaced.default.kdl states that the daemon closes the subscriber. Fix: add that the daemon then closes the subscriber, which subscribes again.
3. Nit, 3629: the .mcp.json example hard-codes /run/user/1000 in a file that a project usually commits. Consider ${XDG_RUNTIME_DIR}/workspaced/projects/web/daemon.sock, if Claude Code expands the variable in .mcp.json (not verified).
4. Nit, 13370 and 13380-13381: the edited wsidle-review lines were not rewrapped.

Checked and correct: the new workspaced rows and their defaults and ranges, the longest timing values of all four programs, wake chosen-tasks, the exit codes of workspaced, workspace-mcp and wsidle, the parameters of all 11 MCP tools, the waiter's sentences, the ws-netd sizes, the wsidle member and check rows, the wsidle-review options, and the commit message. prose-lint --changed 4b5d5518^ passed. Nothing was built or run: the review machine has no cargo.

Reviewed up to: 4b5d551825be86f26881ea3a75567f71d87d0280
