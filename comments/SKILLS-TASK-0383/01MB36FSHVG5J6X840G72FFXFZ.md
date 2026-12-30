+++
by = "dt-office"
at = 2026-12-30T10:03:48Z
+++

Automatic review of SKILLS-TASK-0383 (commit 3463413) and SKILLS-TASK-0384 (commit 0510a4c) by the lead dt-office, with code-reviewer in a fresh agent. No MAJOR finding.

- 0383: `taskctl review send-back --help` and `auto-send-back --help` of taskctl 0.50.0 list `--reviewed-up-to`. Step 4 of project-office and the send-back row of task-tracker pass it. test_lead_permissions.py checks that the hook allows the command of step 4. The fragment states the change.
- 0384: task-tracker and the fragment state the purpose of the McpEvents rule and the developer's check, not an observed result. The Dockerfile comment states the remaining risk, and a new test fails when another MCP server is connected while the rule has no specifier.
- pytest on test_lead_permissions.py, test_task_tracker_skill.py and tools/test_container_images.py: 198 passed. run-static-checks.sh, check_changelog.py, prose-lint and check_commit_message.py: exit 0.

Two MINOR findings and three NITs go to a follow-up handoff: the README still states taskctl 0.28.0 as the minimum, and the test of 0384 reads only one form of the COPY line.

Not run by the reviewer: the full test run of skills, and the check on the host of whether Claude Code asks before an McpEvents subscription.

Reviewed up to: 0510a4c2473cdb4c8143a8a9d19d1f79574b345d
