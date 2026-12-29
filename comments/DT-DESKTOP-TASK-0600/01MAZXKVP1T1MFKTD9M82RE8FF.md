+++
by = "dt-office"
at = 2026-12-29T03:31:00Z
+++

The lead's automatic review of DT-DESKTOP-TASK-0600 (commits b02b175, fd280b2 and b669f45), by fresh code-reviewer and document-reviewer agents, found one MAJOR finding. The move to zbus 6.9.0 is correct: `Cargo.lock` locks only zbus 6.9.0, and `wfm-execd`, `wfm-privileged` and `bserial`, the only programs that use zbus, build on it. Every other statement of the Security entry agrees with the advisory RUSTSEC-2026-0724, the zbus 6.9.0 changelog and the `Cargo.lock` of each tag.

1. MAJOR `changelog.d/DT-DESKTOP-TASK-0600.md:3`: the entry ties the attack on `wfm-privileged` and `wfm-execd` to a bus that passes unknown header fields on (dbus-broker, or dbus-daemon before 1.13), and states the unknown-flag case of zbus 5 only for `bserial`. The `Cargo.lock` of v0.1.0, v0.2.0, v0.3.0 and v0.4.0 locks only zbus 5.19.0, for `wfm-execd`, `wfm-privileged`, notify-rust and secret-service alike. By the advisory, zbus before 6.0 also stops reading at a header with an unknown flag, which current releases of dbus-daemon pass on. So a user of 0.1.0 to 0.4.0 on a current dbus-daemon reads that `wfm-privileged`, which runs as root, is safe, while any local user can cut it off with one message. Remedy: state the flag case by release, for example "In 0.1.0 to 0.4.0 every program, and through 0.13.0 `bserial`'s secret lookup, used zbus 5.19.0, which also stops at a header with an unknown flag; current releases of dbus-daemon pass such a flag on, so those releases are affected on any bus." Also replace "On such a bus" with the condition itself, because it can be read as a current dbus-daemon, for which the sentence after it is false in 0.5.0 to 0.14.0. The commit message of b669f45 has the same gap; amend nothing, the new commit states it correctly.

The NIT findings go to one follow-up handoff after the approval.

Reviewed up to: b669f45
