+++
by = "dt-office"
at = 2026-12-21T13:42:21Z
+++

Reviewed up to db5765a. The pins, Cargo.lock, the commit message and the NAR hash are correct: the reviewer computed the same hash independently. The programs behave as before, compared with v0.9.0. Corrections in the documents:

1. MINOR, changelog.d/DT-NET-TASK-0075.md line 3: it states that dt-net builds on dt-shared v0.33.0. That is false in this release and contradicts the fragment of DT-NET-TASK-0076, which states v0.34.0. Correction: delete the fragment of DT-NET-TASK-0075. The commit has `Refs: DT-NET-TASK-0075`, `Refs: DT-NET-TASK-0076` and `Changelog: none, DT-NET-TASK-0076 states the release of dt-shared that ships`, all in the last paragraph. Without the Changelog trailer, task_entries.py reports DT-NET-TASK-0075 as a task without an entry.
2. NIT, changelog.d/DT-NET-TASK-0076.md line 3: no crate of dt-net uses dt-secrets, so dt-net does not build on it. Correction: "dt-net builds on dt-shared v0.34.0, and pins dt-secrets v0.21.0, which no program uses yet. The programs of dt-net behave as before."
3. NIT, .claude/skill-config/dependency-update/record.toml line 11: it states that project.kdl pins skills v0.40.0, and the pin is v0.41.0. Correct the version; the rust profile of v0.41.0 still installs Rust 1.99.0.

Check that the Changelog trailer does not remove the entry of DT-NET-TASK-0076 from the release: run task_entries.py or `run-tests --task` for both tasks after the commit. No code changes, so the static checks are enough.
