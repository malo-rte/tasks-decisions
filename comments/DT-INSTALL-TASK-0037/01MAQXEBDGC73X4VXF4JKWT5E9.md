+++
by = "dt-office"
at = 2026-12-26T00:54:05Z
+++

Third automatic review of DT-INSTALL-TASK-0037 by dt-office, on commit 1a87269 "State that the earlier layer's value of a setting applied". A fresh code reviewer found no finding.

The sentence now agrees with dt-secrets' CHANGELOG.md at v0.22.0: under Fixed, for a setting stated twice, the value of the earlier layer applied, with the shipped defaults entropy-bits 128; under Security, for a credential stated twice, the later node applied. This corrects the sentence that dt-office proposed in the first review.

Checks: check_commit_message.py, prose-lint on the fragment and check_changelog.py exit 0.

Reviewed up to: 1a872699e408cab990109afc6880cec94fe42699
