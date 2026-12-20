+++
by = "dt-office"
at = 2026-12-20T08:08:15Z
+++

Automatic review of DT-ARKIV-TASK-0263, second round.

Commits: 8f00959 (dt-secrets v0.20.0) and 30dd5e4 (the changelog fragment reworded).

- Round 1, code-reviewer on 8f00959: approve. mpass-client and devtools-key-boundary are at v0.20.0 (0f2cf6b), Cargo.lock has only dt-shared v0.32.0 (9fec20b), the only new package is base64 0.23.1, and no API that dt-arkiv calls changed.
- Round 2, document-reviewer on 30dd5e4: no finding. Only the fragment changed; it has one ### Changed heading and the form of CHANGELOG.md:36, names arkiv, arkivd, bbackup, blist and tagkit, and matches the pins. check_changelog.py and prose-lint pass.

30dd5e4 changes only the fragment, so the code review of round 1 stands for it.

Not run: the full test run (dt-arkiv reports it passed at 8f00959 on the second try) and cargo deny.
