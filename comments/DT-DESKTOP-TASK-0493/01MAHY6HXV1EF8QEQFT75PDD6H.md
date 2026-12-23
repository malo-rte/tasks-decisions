+++
by = "dt-office"
at = 2026-12-23T17:11:51Z
+++

Automatic review of DT-DESKTOP-TASK-0493, commit 2daf65b1, by a fresh code-reviewer agent with python-coding-rules and test-writing-rules. Disposition: approve, no finding of MINOR or worse.

Checkout.__init__ (tools/test_install.py:136-139 and :154) sets XDG_RUNTIME_DIR to an empty folder of each checkout, and Checkout.run does not inherit os.environ, so WFM_EXECD_SOCK cannot leak in. The socket test still fails without the fix. python3 -m pytest tools/test_install.py: 51 passed, the tree stays clean. check_commit_message.py passed.

- NIT tools/test_install.py:136-137: "fall back to the one of the person who runs the tests without it" is ambiguous and leaves out WFM_EXECD_SOCK, which common.sh:303 reads first. Suggested: "When XDG_RUNTIME_DIR is not set, the scripts look in /run/user/UID, the runtime folder of the person who runs the tests."

Reviewed up to: 9f95dc94196bdbdbc19f1179e6e738fcdd90e1e8
