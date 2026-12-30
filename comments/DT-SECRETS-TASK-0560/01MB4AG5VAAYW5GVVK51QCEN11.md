+++
by = "dt-office"
at = 2026-12-30T20:33:09Z
+++

Automatic review of DT-SECRETS-TASK-0560 (b1e74be, 5879d1a, e4083a7) by the lead dt-office, with code-reviewer and project-security-review in a fresh agent. The memory lock reports in STATUS and the doctor, the doctor warning for a daemon that caches nothing, STEP-DOWN (DES-0001, owner-only control socket) and the unit of mpass-secretd are right; 707 tests of mpass-proto, mpass-store, mpass-client, mpass-secretd and mpass-cli passed, among them the five new component tests; `tools/test_user_units_enabled.py` (11) passed and shellcheck of `dt-mpass.install` was clean. The lead's acceptances (the start through the unit is DT-SECRETS-TASK-0648; the packaging check replaces a real install) are no finding.

MAJOR `packaging/arch/dt-mpass.install:17-23`, `packaging/debian/rules` (`dh_installsystemduser -pdt-mpass`), `daemon/mpass-secret-serviced/src/main.rs:115-121` and `:200-202`: the packages enable `mpass-secret-serviced.service` for every user's service manager (root, a greeter user, users without mpass), and with no repository that sets `secret-service=#true`, or with a configuration it cannot read, the bridge still requests `org.freedesktop.secrets` and serves no collections. A user who runs GNOME Keyring, KWallet or KeePassXC can lose the name to it at login, depending on the order of the session's start, and that user's libsecret programs then cannot store or read passwords. The unit's comment (`mpass-secret-serviced.service:8`, "Enabling this unit is the coarse opt-in") and MAN-0003, chapter on the Secret Service (about lines 2811-2826, "Running the helper is the on/off switch", "steps aside"), are no longer true. The office's handoff asked to enable the unit, but not to take the name from a user who did not opt in.
Remedy: `mpass-secret-serviced` requests no bus name when no repository opts in, and exits 0 with a log line that states why; add a component test with an empty configuration that checks that the name is not requested. Correct the unit's comment and the chapter of MAN-0003: what the package enables, that a user without an opted-in repository keeps their own keyring, and how to mask the unit.

Fix in the same change:
- MINOR `lib/mpass-store/src/cache.rs:130`: `placed` counts no lock failure for `NotPlaced::NoMapping`. After `mlockall(MCL_CURRENT | MCL_FUTURE)` under a finite limit, the `mmap` of `LockedBytes::new` fails with EAGAIN at the limit, the secret is not cached, `lock-failures` stays 0 and `mpass doctor` reports locked memory. The acceptance asks that a failed lock be reported. Count a failed mapping in `lock_failures`, or return `NotLocked` for EAGAIN and ENOMEM, and unit-test `placed` with each error.
- MINOR `packaging/arch/dt-mpass.install:23`: `systemctl --global enable $UNITS || return 0` ignores a failed enable without a message (SH-20, SH-22). Print a warning on stderr with the command to run by hand.

The other MINOR and NIT findings go to a follow-up handoff after the approval.

Reviewed up to: e4083a7df34d5037e23f7439e3e67ecee1898b12
