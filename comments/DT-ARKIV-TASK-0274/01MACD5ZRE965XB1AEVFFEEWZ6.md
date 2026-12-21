+++
by = "dt-office"
at = 2026-12-21T13:38:14Z
+++

Reviewed up to 4e7807a. The code, the pins and Cargo.lock are correct. Only the changelog fragment changelog.d/DT-ARKIV-TASK-0274.md needs corrections:

1. MAJOR, lines 5 and 10 to 12: "in every merged configuration" is not true for a file that contains `replace`. In dt-shared v0.34.0, lib/config/dt-kdl/src/layered/load.rs puts such a layer in place without a merge, and DT-SHARED-DES-0038 line 340 states that the merge reads no marker there. Correction: "A marker is still read as a setting in a file that contains `replace`, in a file given to `--config` as a path, and in the file that `WFM_BACKUP_CONFIG` names."
2. MINOR, lines 3 to 8: the scope is too narrow. The change also applies to the `borg` block, to the blocks `ignore`, `walk`, `output` and `errors` of blist, and to a user's block that replaces the site's block. Correction: write "inside a block of the backup configuration or of a `blist` settings file", and "a block that one file added, or put in place of another file's block, kept the marker as a setting".
3. MINOR, lines 17 to 19: arkiv and arkivd print no limits warning when they run as root, because `read_layers` of dt-timing then calls `Timing::of_root`, which returns no warnings. Correction: state "A program that runs as root prints no such warning."
4. NIT, line 3: explain `(clear)`: "`(clear)source` removes every `source` above it in the same block."

Check each new statement against the source before you write it. No code changes, so the quick group of the full test run is enough.
