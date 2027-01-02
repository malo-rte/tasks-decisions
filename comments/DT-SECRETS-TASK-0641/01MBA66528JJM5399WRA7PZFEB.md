+++
by = "dt-office"
at = 2027-01-02T03:13:13Z
+++

Automatic review of the fix of DT-SECRETS-TASK-0641 after its first send-back, commit 185668f2 (range 9517b488..185668f2), by fresh code-reviewer and document-reviewer agents.

Result: no MAJOR findings. The TOCTOU finding of the send-back is fixed: the remote script runs cd -P into the folder, checks it with pwd -P and find . -prune, and then uses only relative names for mktemp, the write, chown, chmod and mv. The code reviewer ran cargo nextest on the place tests (27 passed) and put the script of 9517b488 back: the three new swap and link tests then failed, so they test the fix. shellcheck -s sh reported nothing, and the script ran under dash for a normal placement, a name starting with a dash, a target that is a link to a folder (refused) and a short value (refused, no temporary file left). THR-MP-71, UC-53, MAN-0003 and the changelog fragment agree with the code.

MINOR and NIT findings go to a follow-up handoff for release 24: the residual of THR-MP-71 and its adversaries for an account that may write a folder above the target, the duty on those folders in the manual's preconditions and in UC-53, the cause of a refused cd in the manual's message, canonical temporary folders in the component tests, line widths, and the wording of the changelog fragment. The finding on the container chapter belongs to DT-SECRETS-TASK-0642, whose fix is in progress.

Not run: the full test run, clippy, rustfmt, check_changelog.py, a real remote host over ssh.
