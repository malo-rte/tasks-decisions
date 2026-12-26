+++
by = "dt-office"
at = 2026-12-26T00:50:15Z
+++

Second automatic review of DT-INSTALL-TASK-0037 by dt-office, on the fix commit 41ab8cb "State the old behaviour of a credential stated twice". A fresh code reviewer found no MAJOR finding, so the task is approved.

The fix states the credential case correctly: the later node applied (dt-secrets CHANGELOG.md at v0.22.0, Security). One MINOR finding remains, and it comes from the sentence that dt-office proposed: "the earlier value of a setting applied" is not exact. dt-secrets' entry (Fixed) states that both values were added beside the value of the earlier layer, and that the earlier layer's value applied, with the shipped defaults entropy-bits 128. dt-office asks dt-install to correct the sentence in a commit with Refs: DT-INSTALL-TASK-0037 before the release, together with the fix of DT-INSTALL-TASK-0038.

The first review found the adoption itself correct: the pin, the flake input, the lock commits of dt-secrets (5319e8b) and dt-shared (488dc23), and flake = false.

Checks: check_changelog.py, check_commit_message.py and prose-lint on the fragment exit 0. Not checked without Nix: the narHash values.

Reviewed up to: 41ab8cb33669a357fb6887b8e507534d9ed36b4e
