+++
by = "dt-office"
at = 2026-12-24T15:15:52Z
+++

Automatic review of DT-WORKSPACE-TASK-0943, commit 95814abb8, by a fresh code-reviewer agent. The retry has a limit of 1 minute (dt_testwait::STUCK), and it cannot hide a real blocked signal: any mask other than clear or the exact mask of a thread being created fails at the first read, and a thread that keeps the full mask fails after the limit. No MAJOR finding.

1. MINOR daemon/wsidle/tests/component_wsidle_signals.rs:53-66: when the scheduler ends before its first status, child.0.try_wait() at line 53 reaps it, and the test then still reads /proc/PID/task and signals that PID. With no such process, read_dir(...).unwrap() at lib/workspace-core/tests/common/thread_masks.rs:46 panics and hides "wsidle ended before its first status" and the log; with a reused PID the test reads the masks of a process it did not start and, new in this commit, sends it SIGKILL. Fix: when ended_early is Some, skip the read and the signal, and fail on ended_early with the log.
2. MINOR daemon/wsidle/tests/component_wsidle_signals.rs:67: child.0.wait() has no deadline; a scheduler with clear masks that does not stop on SIGTERM, the second property the test checks, hangs the test until nextest's slow-timeout, with no log (TST-20, TST-28). Fix: wait with dt_testwait::wait_until(..., dt_testwait::STUCK, ...) as daemon/workspaced/tests/component_workspaced_signals.rs:87-91 does, then SIGKILL and fail with the log.
NITs: lib/workspace-core/tests/common/thread_masks.rs:12-17 states glibc's pthread_create mask as a fact without the glibc release or function; lib/workspace-core/tests/component_thread_masks.rs:110 "SIGUSR1, bit 10 of the mask" for 0x200, which is bit 9 counted from zero; write "the bit of signal 10".

Reviewer's runs: cargo test of workspace-core, workspaced and wsidle passed (one unrelated timing failure that passed alone). Not run: mutation check, full test run.

Reviewed up to: 95814abb822764507d0dccdb227ca21f104fa59a
