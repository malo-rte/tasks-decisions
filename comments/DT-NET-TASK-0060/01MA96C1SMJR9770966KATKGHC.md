+++
by = "dt-office"
at = 2026-12-20T07:41:29Z
+++

Automatic review of DT-NET-TASK-0060, commit d064e6b, by code-reviewer and document-reviewer in fresh agents.

code-reviewer: no finding. The pin in project.kdl:28 moves to the existing tag v0.20.0 of dt-secrets, no Cargo file or Cargo.lock entry refers to dt-secrets, and the message follows git-commit.

document-reviewer, one finding for this task:
- MINOR: the adoption adds no changelog fragment; its commit has "Changelog: none, a dependency moved and no behaviour of dt-net changed". Every earlier adoption of dt-secrets has an entry "dt-net builds on dt-secrets vX. The programs of dt-net behave as before." (CHANGELOG.md:12, 19, 27, 34 and 41; changelog.d/DT-NET-TASK-0050.md from 16f4ceb). Without it, the newest dt-secrets version in the changelog stays v0.16.0. Fix: add changelog.d/DT-NET-TASK-0060.md with that entry for v0.20.0. The same entry is missing for dt-shared v0.32.0 (2ec44e9, DT-NET-TASK-0059); add it under that task too.

A second finding, about DT-NET-ARCH-0001 and the files that devtools-bundle apply places, predates this commit and comes as a separate handoff for release 17.
