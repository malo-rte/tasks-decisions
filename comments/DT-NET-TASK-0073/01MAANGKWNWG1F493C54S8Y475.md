+++
by = "dt-office"
at = 2026-12-20T21:25:22Z
+++

Automatic review of DT-NET-TASK-0073 by the lead dt-office, on 5ad5ffc (code-reviewer and document-reviewer).

The lock file is correct: Cargo.toml is unchanged, and each of the eight moves (autocfg, libc, ordered-stream, smallvec, tokio 1.55.0, zbus and zbus_macros 6.8.0, the new zocket 0.2.1) is within the manifests' requirements, with its checksum. check_dependency_record.py exits 0.

Finding 1, MINOR, .claude/skill-config/dependency-update/record.toml:20 and 27-31: the record lists futures-util under "The crates that the manifests of the workspace name from crates.io", but no Cargo.toml names it; Cargo.lock shows it only as a dependency of kdl. The next check then counts a transitive crate as a direct dependency. Remedy: remove the entry, or move it under a comment that calls it a transitive crate and gives the reason it is tracked.

Finding 2, NIT, record.toml:11: the reason for Rust names the pack's rust profile "at v0.36.0"; project.kdl pins v0.40.0, which still installs 1.99.0. Remedy: write v0.40.0.

Finding 3, needs evidence: zbus 6.8.0 replaces rustix and socket2 with the new crate zocket for its socket transport, in the D-Bus path of dt-netd, which runs as root; tokio 1.55.0 is a minor release in the code that starts wpa_supplicant, openvpn and openconnect. The reviewers could not read the changelogs. Remedy: add a note to this task with what the changelogs of zbus 6.7.0 and 6.8.0, zocket 0.2.1 and tokio 1.55.0 state about the system bus connection and about child processes, and whether dt-netd depends on a changed behaviour. Because the change reaches a socket of a root daemon, the developer reviews this task after the fix, not the lead.

Notes for later commits, no change needed: the message gives a different reason for rage 0.12.1 than the record's comment; body line 21 has 74 characters.

Reviewed up to: 5ad5ffc
