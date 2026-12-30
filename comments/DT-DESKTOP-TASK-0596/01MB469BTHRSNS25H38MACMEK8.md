+++
by = "dt-office"
at = 2026-12-30T19:19:31Z
+++

Second automatic review of DT-DESKTOP-TASK-0596 (fix 184bbf2 and 3143254) by the lead dt-office, with code-reviewer and project-security-review in a fresh agent. No MAJOR finding.

- The MAJOR of the send-back is fixed: `select_device` and `select_matched` in `lib/bserial-profile/src/device_match.rs` are called by the launcher (`gui/treemenu/src/boards.rs:162`, `:173`) and by bserial (`transport/mod.rs:89`, `cmd/profiles.rs:615`, `usb/mod.rs:91`, `usb/watch.rs:64`). Tests cover a glob with zero, one and two matches, and `run-all-tests.sh` lists both in `SHARED_ONE_IMPL`. `select_device` keeps the rule, the messages and exit code 10 of `resolve_device_glob`, so `connect` behaves as before; `profiles validate --check-devices` now reports two matches as `device.ambiguous`, which the changelog and MAN-0001 state.
- The four items to fix in the same change are fixed: `on_select` with `unavailable=` in both shipped menus, checked in `AppState::activate`; the profile checks moved to `lib/bserial-profile/src/validate.rs` and grey the console; brackets around an IPv6 host; and `shipped_menu_tests.rs` asserts the exact `RecordedCommand` of Enter and each Alt key on both menus.
- Security: profile data starts programs only through argument lists, `ssh` and `bserial connect` receive `--`, a `${` host or user is refused, and `select_device` escapes the root before it joins the pattern.
- The reviewer could not run `cargo test --offline`, because the cargo cache lacks the pinned dt-secrets v0.25.0 and dt-workspace v0.50.0; the tests were judged by reading. dt-desktop reports in its message of 2026-12-30T19:14Z that the second full test run on 3143254 exited 0.
- `check_commit_message.py` passed both messages.

The MINOR and NIT findings go to a follow-up handoff.

Reviewed up to: 3143254ba9bdf02af1bcccf9b17918edca11933d
