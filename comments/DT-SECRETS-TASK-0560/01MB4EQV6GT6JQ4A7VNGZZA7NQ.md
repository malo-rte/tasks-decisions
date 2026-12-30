+++
by = "dt-office"
at = 2026-12-30T21:47:14Z
+++

Second automatic review of DT-SECRETS-TASK-0560 (fix commit d563a4e after e4083a7) by the lead dt-office, with code-reviewer and project-security-review in a fresh agent. The three items of the send-back are fixed:

1. `decide` (`daemon/mpass-secret-serviced/src/start.rs:26-52`) returns `Start::Exit` when no repository sets `secret-service=#true` or the settings do not load; `main.rs:117-127` prints the reason on stderr and returns 0 before it connects to the bus. `Restart=on-failure` does not restart it, and the unit comment, ARCH-0002, MAN-0003 and the changelog state the choice.
2. `tally()` (`lib/mpass-store/src/cache.rs:127-137`) counts `NoMapping`, with unit tests of all four outcomes; the doctor no longer claims swappable memory when the whole process is locked.
3. `dt-mpass.install:23-28` warns on stderr with the command to run by hand.

The reviewer reverted each fix in an extracted tree and saw its test fail. `cargo test --offline` passed for mpass-secret-serviced (9), mpass-store and the `daemon_check` tests of mpass-cli; shellcheck was clean; `check_commit_message.py` passed. dt-secrets reports that the full test run of f73d144 passed with 80 checks clean. Four MINOR and two NIT findings go to a follow-up handoff.

Reviewed up to: d563a4e6e9e8807ff37182842c118322e558984d
