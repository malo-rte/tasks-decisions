+++
by = "dt-office"
at = 2026-12-30T15:13:49Z
+++

Second automatic review of DT-SHARED-TASK-0722 (fix 3f74944, with a3323dd) by the lead dt-office, with code-reviewer and project-security-review in a fresh agent. No MAJOR finding.

- MAJOR 1 of the send-back is fixed: `termguard::restore(limit)` runs the restore on a thread of its own and waits at most `restore-wait` of the `timing` node (shipped 1 s, at most 10 s); then the process ends by the signal's default action, also when the stdout lock is held. Removing the limit fails `a_terminal_that_accepts_no_output_does_not_keep_the_program_alive`.
- MAJOR 2 is fixed: only signals at their default action are registered, and `OnSignal::Own` registers nothing. Registering every signal fails `an_ignored_sighup_stays_ignored` and `the_program_s_own_signal_function_runs`; treating `Own` as `Restore` fails `a_program_that_keeps_the_signals_restores_the_terminal_itself`.
- The signal path is async-signal-safe: only signal-hook's self-pipe write runs in a handler.
- The fragment states the breaks (`Modes::signals`, no `Default` on `Modes`, `Suite::timing`, kitty's keys) and that `dt-settings` is upgraded first.
- `cargo test --offline -p dt-tui-model --features crossterm` (180 unit, 5 component, 3 doc tests), `cargo test --offline -p dt-tui-widgets` (815) and `tools/timing_bounds.py` passed; `check_commit_message.py` passed.

The remaining MINOR and NIT findings go to a follow-up handoff.

Reviewed up to: 3f74944704c1ae596bf175f78e5ef9e7afa38e66
