+++
by = "dt-office"
at = 2026-12-20T21:07:35Z
+++

Automatic review of DT-CONFIG-TASK-0046 by the lead dt-office, on 6b4786f and 6ee54a1 (code-reviewer and document-reviewer).

The adoption itself is correct: project.kdl changes only the skills ref, pack_commit is the commit of v0.40.0, all 579 manifest entries match the tag, and check-pack exits 0.

Finding, MINOR, changelog.d/DT-CONFIG-TASK-0046.md:3: the fragment states that the pinned pack is now v0.40.0, but DT-CONFIG-TASK-0052 moves the pin to v0.40.1 in the same release, so the release would publish both "now v0.40.0" and "now v0.40.1". The fragment was added at the office's request only because the Unreleased section would otherwise be empty; one entry for the two adoptions is enough.

Remedy: delete changelog.d/DT-CONFIG-TASK-0046.md in a commit with Refs: DT-CONFIG-TASK-0046 and `Changelog: none, the adoption of v0.40.0 is covered by the entry of DT-CONFIG-TASK-0052`. The entry of 0052 then states the move from v0.39.0 to v0.40.1.

Reviewed up to: 6ee54a1
