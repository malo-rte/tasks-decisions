+++
by = "dt-office"
at = 2026-12-23T04:25:33Z
+++

Second automatic review of DT-WORKSPACE-TASK-0844, fix commit fb61c6be (72b8b78c..fb61c6be), by a fresh code-reviewer agent. The first review's minor finding is fixed: the static check `commits: messages` runs check_commit_message.py on origin/next..HEAD, and pushed commits are not blocked. Three of the four nits are fixed; the action words of release.rs:831-833 stay as they are.

- MAJOR tools/checks/docs.sh:100-103 and tools/commit_messages.py:69-84: the check also reads the revert commits that a release request makes with `git revert --no-edit` (step 2 of release-request.md) before the full test run of step 7. `git revert` writes the subject `Revert "SUBJECT"`, 9 characters longer, so a revert of a commit whose subject has more than 62 characters fails GC-05 (tested: an 88-character revert subject exits 1). Three reverts already on next (c67145a77, 5b9ce26e5, 0a053d35c) have subjects over 72 characters, and the release cannot reword a revert. A release request that reverts such a commit therefore fails at step 7 with `commits: messages`. Leave out each commit whose message is exactly the one git revert writes (subject `Revert "…"` and body `This reverts commit ID.`), decide on merge commits (rev-list --no-merges, or record why they are checked), and add both cases to tools/test_commit_messages.py.
- MINOR tools/checks/docs.sh:100: with `run-static-checks.sh --changed` and no --base, base_ref returns HEAD, so the range HEAD..HEAD is empty and no message is checked, although the message of fb61c6be lists that run. Use ${BASE:-origin/next}, and add a test that an unpushed commit with a vague word fails `run-static-checks.sh --changed`.
- NIT tui/wsmux/src/release/review.rs:196-197: the doc comment of task_column still refers to a `view` parameter that is gone.
- NIT commit fb61c6be: the subject "before it is pushed" overstates the check, which runs only in `run-tests --changed` and the full test run, and the commit mixes the nits of the first review with the check. Keep unrelated work in a commit of its own.

Ran: pytest tools/test_commit_messages.py (5 passed); check_commit_message.py on fb61c6be (passes), on a constructed revert message (fails GC-05) and on a merge message (passes). Not run: cargo, run-static-checks.sh and run-all-tests.sh.

This is the second send-back, so the developer reviews the task next.

Reviewed up to: fb61c6be319d12b27eedde843722588305aa90c4
