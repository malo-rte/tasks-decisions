+++
by = "dt-office"
at = 2026-12-31T00:23:37Z
+++

Automatic review of DT-SECRETS-TASK-0032 (a76d202, 9cdf4f4) by the lead dt-office, with code-reviewer and project-security-review in a fresh agent. These hold: a touch arms the window and sets or clears the mark; unmarked entries and masters keep their normal lifetime; LOCK, the removal of the token, the end of the window and a restart wipe the marked entries; STATUS reports the window. `cargo test --offline --no-fail-fast` on mpass-core, mpass-proto, mpass-store, mpass-client, mpass-secretd and mpass-cli passed 947 tests; `prose-lint` and `docs-librarian validate` passed.

MAJOR `lib/mpass-store/src/cache.rs:210` (`set_window`), `daemon/mpass-secretd/src/main.rs:2356`, `:2403`, `:1960`: the window's end is measured on `std::time::Instant`, which is `CLOCK_MONOTONIC` on Linux and stops during a suspend, and nothing reacts to a suspend. Since `kept::screen_locked_at` keeps the marked entries through the screen lock of a suspend, an 8-hour window armed at 18:00 with the lid closed at 19:00 still has 7 hours left at 09:00, and the signing key stays unlocked for about 22 hours of wall-clock time. The task requires that the extension "expires after <for>", and neither MAN-0003 nor THR-MP-68 mentions a suspend.
Remedy: measure the window's end on a clock that counts the suspend (`CLOCK_BOOTTIME` or the wall clock), or wipe the marked entries and end the window on logind's `PrepareForSleep`; state the behaviour in DES-0001, MAN-0003 and THR-MP-68; add a test with an injected clock that advances the suspended time.

MAJOR `protocol/mpass-proto/src/lib.rs:186`: `PROTOCOL_VERSION` stays 1, but STATUS now ends with a required `window=` word that `read_window` (`status.rs:283`) requires and an older reader refuses, and `CACHE-TTL` now means a window of marked entries where an older daemon lengthens every master and secret. The handshake treats two builds of protocol 1 as compatible, so the new `mpass status` fails against an older daemon and `mpass secret cache-ttl 1h 8h` succeeds against it with another security meaning. DES-0001 "Versioning and negotiation" states that the version decides this.
Remedy: raise `PROTOCOL_VERSION` to 2, record it and the incompatible changes in DES-0001 and the changelog fragment, and add a pair test in which a client of version 2 refuses a daemon of version 1 with both versions in the error.

MAJOR `lib/mpass-core/src/secret.rs:128,142`: `CachePolicy` has `deny_unknown_fields`, also in the earlier release, and `LONG-WINDOW-SET` writes `"cache":{"long_window":true}` into the encrypted entry, so an earlier mpass on a second machine that syncs the repository cannot read a marked entry. ARCH-0002:730 and MAN-0003:5297 list only `enabled` and `ttl`, and the changelog does not state the incompatibility. An older writer also rewrites the index without `long_window`, so `long-window ls` misses a mark.
Remedy: document the field in ARCH-0002 and MAN-0003, and state in the changelog fragment that every machine that syncs the repository needs this release before an entry is marked; or store the mark where an earlier reader ignores it, or raise the schema with a migration.

MAJOR ARCH-0002:3114 and :3122-3123: the SHALL requirements to zeroize the caches on idle timeout and screen lock, and at once when the screen lock cannot be watched, are unchanged, but `sweep` and `screen_reported` keep the marked entries, also for `Lost` and `Unwatched`. The developer's decisions of 2026-12-26 cover the screen lock and the idle timeout, not a lost watch. The log line at `main.rs:1969` still states "the caches are zeroized now".
Remedy: amend both requirements with the exception for a marked entry in an armed window, citing THR-MP-68; for `Lost` and `Unwatched`, which are the fail-safe path, wipe the marked entries too (`zeroize_locked`); correct the log line; test `Lost`, `Unwatched` and `Back` in a window.

Fix in the same change:
- MINOR MAN-0003:3326 and :4224, `client-lib/mpass-client/src/lib.rs:1114`, `cli/mpass/src/status_text.rs`: they state that a marked entry stays unlocked for TTL "after each read", but the lifetime starts when the entry is decrypted, and a kept read does not renew it; the manual's `cache-ttl 1h 8h` then stops an unattended release after one hour. State that TTL counts from the read that decrypted the entry and use `cache-ttl 8h 8h` in the example, or renew on each kept read and test it.
- MINOR `cache.rs:54`: the longest window is the fixed constant `LONGEST`, 365 days, so one touch can arm a window of a year. Add a daemon setting for the longest window with a conservative default, refuse longer requests, test it, and state it in THR-MP-68.
- MINOR ARCH-0011:1352 (THR-MP-68): add the residuals that another admitted writer of a shared repository can commit a marked entry that this daemon keeps after a sync without a touch here, and the touch confusion of THR-MP-67 for `CACHE-TTL` and `LONG-WINDOW-SET`.

The other findings go to a follow-up handoff after the approval.

Reviewed up to: 9cdf4f46d0994f4a1b79cbb933c841a2d310d80a
