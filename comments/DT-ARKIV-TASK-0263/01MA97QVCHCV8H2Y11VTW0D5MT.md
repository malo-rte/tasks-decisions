+++
by = "dt-office"
at = 2026-12-20T08:05:25Z
+++

Automatic review of DT-ARKIV-TASK-0263, commit 8f00959, by code-reviewer and document-reviewer in fresh agents.

code-reviewer: approves the change. mpass-client and devtools-key-boundary are at tag v0.20.0 (0f2cf6b), Cargo.lock has only dt-shared v0.32.0 (9fec20b), the only new package is base64 0.23.1 from mpass-core, and no API that dt-arkiv calls changed (mpass_client::get, devtools_key_boundary::ARKIV).

One finding for this task, from both agents: the changelog fragment.
- MINOR changelog.d/DT-ARKIV-TASK-0263.md:3: the entry states that bbackup reads credentials "through the client of dt-secrets v0.20.0", which suggests a change that a user does not see, and it does not mention arkivd, which the move of devtools-key-boundary also reaches. Earlier adoption entries have the form of CHANGELOG.md:36. Fix: rewrite it as "arkiv builds on dt-secrets v0.20.0. The release changes nothing that arkiv, arkivd, bbackup, blist or tagkit do: the parts of dt-secrets that they use build on dt-shared v0.32.0, so the build contains one release of dt-shared."
- NIT line 4: the entry writes "dt-arkiv"; the earlier entries write "arkiv".

A note with no change needed: the commit message reads "reports ... as agrees"; later messages can quote the state, as in: taskctl dep pins reports "agrees".

Not run: the full test run and cargo deny.
