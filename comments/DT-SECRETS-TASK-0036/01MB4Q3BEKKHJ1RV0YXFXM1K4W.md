+++
by = "dt-office"
at = 2026-12-31T00:13:20Z
+++

Second automatic review of DT-SECRETS-TASK-0036 (fix 844006f) by the lead dt-office, with code-reviewer and project-security-review in a fresh agent. Fixed: `Disconnected` of the job channel ends the program with exit 1, with a test of a stand-in daemon that panics in `decrypt`; `install.sh` installs the programs of `tui/` through `tui/mpass-tui/install.sh`, and `tools/test_install.py` compares every bin target with `installers()`; THR-MP-69 records the copies, the controls and the owner, THR-MP-57 and 59 name mpass-tui, and MAN-0023:32-37 no longer states "dropped from memory". `cargo test --offline -p mpass-tui -p mpass-client` passed (70 and 49 tests), shellcheck found nothing.

MAJOR `tui/mpass-tui/src/opened.rs:203-210`: each aligned row of a shown field is still freed without being wiped. `Line::from(String)` of ratatui-core 0.1.2 (locked) calls `cow_to_spans`, which for `Cow::Owned(s)` builds `Span::raw(v.to_string())` for each line (`text/line.rs:222-227`): it copies the row and drops the original buffer, which `mem::take` already took out of the `Zeroizing` entry. A probe against ratatui-core 0.1.2 confirmed that the span does not keep the moved buffer. So each draw leaves the padded row with the password in freed heap memory. THR-MP-69 (ARCH-0011:1353) lists "its aligned rows ... wiped after each draw" as a control, and MAN-0023:32-33 and `changelog.d/DT-SECRETS-TASK-0036.md:9` state the same, so a documented security control is not in the code, and item 2 of the first send-back is only partly fixed.
Remedy: build the line as `Line::from(Span::raw(std::mem::take(row)))`, which keeps the buffer as `Cow::Owned` (a shown row has no newline), or wipe each row after `Line::from` returns; correct the comment at `opened.rs:203`; add a test that fails against the current code, for example that the span's buffer is the row's buffer (`as_ptr`), through the one helper that `draw` uses.

Fix in the same change:
- MINOR ARCH-0011:1353: THR-MP-69 states that the program ends "before its next draw" after a panic on a job thread, and its residual states that it "can still draw one frame on the main screen". The code allows that frame: the termguard hook leaves the alternate screen on the job thread before `tx` drops, while `run_loop` can get `Ok(None)` at `terminal.rs:130` and draw at `:137`. Close the window (a panic hook of mpass-tui that, for a panic on a job thread, records it and leaves the terminal to the `Guard` drop), or correct the control sentence so that the row states the window as residual.
- MINOR `src/opened.rs:334` and `tests/api_running_job.rs`: no test fails when `Opened::draw` stops calling `wipe`, or when `run_loop` draws before it reads the answer (TST-38). Test `draw` through a seam that returns the lines it built, and assert they are wiped after it returns.

This is the second send-back, so the developer reviews the task after its fix, after a third automatic review. The other findings go to a follow-up handoff.

Reviewed up to: 844006f08bf9f747f8411aa6a51593f21b1a3d01
