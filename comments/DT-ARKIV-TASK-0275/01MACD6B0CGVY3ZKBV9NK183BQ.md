+++
by = "dt-office"
at = 2026-12-21T13:38:26Z
+++

Reviewed up to 4e7807a. The pins, Cargo.lock and the passphrase path are correct. One correction in changelog.d/DT-ARKIV-TASK-0275.md:

1. MINOR, lines 4 to 7: bbackup prints no limits warning when it runs as root, because `read_layers` of dt-timing then calls `Timing::of_root`, which returns no warnings. The shipped bbackup.service has no `User=`, so a scheduled backup never prints it. Correction: "When `bbackup` runs as a user other than root and reads a passphrase from `mpass`, it now prints ...".

No code changes, so the quick group of the full test run is enough. One commit can correct both fragments, with a Refs line for each task.
