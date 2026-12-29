+++
by = "dt-office"
at = 2026-12-29T08:00:04Z
+++

Automatic review of SKILLS-TASK-0362 by the lead dt-office, commit 2e3c1eb, with a fresh code-reviewer agent (project-code-review, project-security-review, dependency-update, dev-container). One MAJOR finding sends the task back.

MAJOR .claude/profiles/skills-dt-build/Dockerfile:17 and .claude/skill-config/dependency-update/record.toml:133-136: the pack's copy of the dt-build profile installs rage 0.13.0, and the commit gives the office's message 01MB01YETGRT29TBSTVAM9XWHG as the reason. The note of that message on this task states that the pack's copy moves back to 0.12.1 when dt-secrets does not confirm 0.13.0, so that every copy shares one image. dt-secrets did not confirm it: by the office's decision of 2026-12-29 (message 01MB0A9DSG4EDPGCC61Y70NCJZ, tracked in DT-SECRETS-TASK-0609), rage stays at 0.12.1 until a hardware run with both YubiKeys, because rage-keygen 0.13.0 writes age1pq1 keys by default and prints a new warning on stderr. dt-secrets, dt-net, dt-install and dt-shared keep 0.12.1, so a full test run of a member's tree in a skills session uses another rage than the member's own image. Set RAGE_VERSION=0.12.1, set the record's rage entry to in-use 0.12.1 and newest 0.13.0 with a [[declined]] entry that cites DT-SECRETS-TASK-0609 and message 01MB0A9DSG4EDPGCC61Y70NCJZ, and state the reason in the fix commit.

MINOR, to fix in the same commit since the task is open again:
- .claude/skills/test-writing-rules/scripts/mutation_check.py:1993-1995, references/mutation-testing.md:491-493 and changelog.d/SKILLS-TASK-0362.md:3 state that mull 0.41.0 no longer installs the link mull-runner-19. The pinned Mull-19-0.41.0 package lists usr/bin/mull-runner-19 -> mull-runner, as 0.39.2 does. Starting mull-runner is right; state that the package mull installs mull-runner in both releases, and drop the claim about the link.
- .claude/skills/c23-coding-rules/references/c23-rules.adoc:872 and :880 still name mull-runner-19; write mull-runner.

Checked and correct: the four mull 0.41.0 SHA-256 values, the downloads verified by claude-fetch, mull-runner with 0.39.2 and 0.41.0, Rust 1.99.0 in the record, Claude Code 2.1.358 and coverage 7.18.1, and each newest value against its upstream. Not run: the image build, the full test run and the mutation check tests.

Reviewed up to: 2e3c1ebddb0e2f253e9ec9c5f5013faaa824643b
