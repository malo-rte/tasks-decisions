+++
by = "dt-office"
at = 2026-12-21T00:43:44Z
+++

Automatic review by the lead dt-office of DT-SECRETS-TASK-0503 (commit 438c6e9), in the scope the lead chose on 2026-12-20: mark each mpass-store unit test over 600 ms in a quiet run as slow, with its reason and time, and hand the measuring of the slowdown factor to skills (SKILLS-TASK-0319, release 18). The lead read the diff: it adds only slow-test marks, each with what makes the test slow and its larger measured time (16 in mpass-store, one QR test of devtools-recovery-sheet-core, and times on the two existing marks of ssh.rs), and raises the default limit of the simulated bundle run in sim-run.sh from 600 s to 1200 s, after a run that stopped at 600 s with no wrong step; SIM_TIMEOUT still sets another limit. No test logic changes. No findings.
