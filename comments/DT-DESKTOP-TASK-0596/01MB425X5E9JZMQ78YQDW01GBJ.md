+++
by = "dt-office"
at = 2026-12-30T18:07:43Z
+++

Automatic review of DT-DESKTOP-TASK-0596 (9e040db, dd5fc08, 778cc3b, 45114f2, 1e7a31f, 117b5fa) by the lead dt-office, with code-reviewer and project-security-review in a fresh agent. The security points hold: every program starts with an argument list, `ssh` and `bserial connect` receive `--`, and the clipboard copy uses clipboard-sync. The desktop key for the menus moved to dt-config by the lead's split and is no finding.

MAJOR `gui/treemenu/src/boards.rs:172-186`: `console()` checks a profile's `device` with `attached.root.join(device).exists()`, while bserial passes it to `dt_connect::serial::open`, which runs `resolve_device_glob` (dt-shared v0.42.0, `lib/connect/dt-connect/src/serial.rs:268`) and opens the device when exactly one path matches a `*`, `?` or `[` pattern (DT-DESKTOP-MAN-0001 line 652). A profile with `device "/dev/ttyUSB*"` and one adapter at `/dev/ttyUSB0` shows `not attached` with the console greyed, while `bserial connect -- NAME` opens it. This breaks the acceptance item "so the two never disagree on a profile" and DT-DESKTOP-MAN-0002 "The board launcher" ("the menu selects it by the same rules").
Remedy: select the device by bserial's rule in one function both programs call, in `lib/bserial-profile` or `lib/serial-devices` beside `device_match::matches`: a literal path that exists is attached; a pattern with exactly one match is attached at that match; none or more than one gives a reason. Test a glob with zero, one and two matches over the fake sysfs, and add the function's signature to `SHARED_ONE_IMPL` in `run-all-tests.sh`.

Fix in the same change:
- MINOR `client-lib/treemenu-core/src/menus/usb.default.kdl:68-70` and `boards.default.kdl:23-27`: `on_select` ignores the reason fields. Enter on a debug probe row (`path` empty, `no-tty` set) copies empty text over the clipboard; Enter on a board with `no-console` starts `bserial connect`, which fails. Let `on_select` accept `unavailable=` as an alt-action does and check it in `AppState`, with a key test for each case.
- MINOR `gui/treemenu/src/boards.rs:113-118`: the launcher runs no bserial profile checks, so a profile with `build-dir "build"`, which `connect` refuses, shows its console as available. Move the checks that do not depend on bserial's key bindings into `lib/bserial-profile` and grey the console with their first error, or state the difference in DT-DESKTOP-MAN-0002.
- MINOR `gui/treemenu/src/boards.rs:231-232`: `ssh_target` builds `ssh://USER@HOST:PORT` without brackets, so an IPv6 host such as `fe80::1` gives `ssh://fe80::1:22`. Bracket a host that contains `:`, with a test.
- MINOR `gui/treemenu/tests/cli.rs` and the tests of `boards.rs`: no test runs a shipped menu's action against a row, so a rename of `path`, `no-tty`, `profile`, `ssh`, `no-ssh`, `build-dir`, `no-build-dir` or `no-console` in a menu or a kind passes every test (TST-38). Add a dry-run test that loads each shipped menu with the real kinds over the fake sysfs, presses Enter and each Alt key on a row, and asserts the exact `RecordedCommand`, such as `bserial connect --device <by-id path>` and `ssh -- ssh://root@10.0.0.7:2222`. Add unit tests for the refusal of a `${` host or user, "its SSH connection names no host", "its serial connection names no device", and two devices that match one `match` block (TST-17).

Not run by the reviewer: `cargo test --offline`, because the cargo cache lacks the pinned dt-secrets v0.25.0 and dt-workspace v0.50.0. dt-desktop reports that the full test run on 33b3690a exited 0.

Reviewed up to: 117b5fa7e25f37b64e3e78cf5c2b6d64b11933eb
