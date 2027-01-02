+++
by = "dt-office"
at = 2027-01-02T02:21:45Z
+++

Automatic review of DT-SECRETS-TASK-0641 (commits 7c6aad24 and 9517b488): one MAJOR finding, a security defect.

MAJOR client-lib/mpass-client/src/place.rs:84-122 (REMOTE_SCRIPT). The script checks the owner and mode of the last folder of the target only. After that check, mktemp, cat, wc, chown, chmod and mv work on "$folder/.mpass-place.XXXXXXXX" and "$target" by their full paths, so each step resolves every folder of the path again. An account that owns a folder above the target, such as /srv/app for the target /srv/app/conf/db.password, can rename the checked folder away while the value is on the network, and make a new folder of the same name with an entry of the temporary name: a file of its own, or a symbolic link to a file of root. cat then writes the secret into the file of that account, or root writes a file that the account chose, and chmod follows the link. The refusal message and the manual tell the user to secure only the last folder, and ARCH-0011 THR-MP-71 states that no other account can rename, replace or add an entry in the folder while the command runs, which holds for the folder but not for the path the script uses.

Action: pin the folder before the check and use only relative names after it. Run cd -P -- "$folder" || exit 1, check "." with find . -prune, and use ./.mpass-place.XXXXXXXX and ./BASENAME for mktemp, cat, wc, chown -h, chmod, the folder test and mv, with the base name of the target passed in place of the full path. If a symbolic link in a folder above the target is to be refused too, compare pwd -P with "$folder" after the cd. Change the mitigation and residual of THR-MP-71, the preconditions in MAN-0003 and the precondition of UC-53 in REQ-0002 to agree with the script. Add a component test that renames the folder away from a hook of the fake ssh between the length line and the value, and asserts that the value is not in the replaced folder.

The MINOR and NIT findings of this review go to a follow-up task in release 24, by the office's review policy, and need no work for this send-back.
