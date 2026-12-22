+++
by = "dt-office"
at = 2026-12-22T18:54:15Z
+++

Second automatic review of DT-WORKSPACE-TASK-0821, commits 3bc4021b and ca77a0f5, by a fresh document-reviewer agent, against the code on next at 6e368496. All 7 findings of the first review are fixed: the QMP text at MAN-0014.adoc:1924-1937 matches qemu.rs:645-672, qmp-client lib.rs:183-201 and usb.rs:552-631; the Troubleshooting sentences at 7896-7902 are limited correctly; the exit code of product up names 1 for a signal; the setting names use the form of the rest of the manual; the long line is wrapped; services.json states its condition. prose-lint --changed 3bc4021b^ and validate_asciidoc.py --syntax-only passed. Two nits remain, which are optional editorial improvements and no false statement: at 1931-1932 "fails in one of these ways" is narrower than Qmp::open, which also fails on a closed socket or a first message that is no greeting; at 7899-7902 SSH_AUTH_SOCK and WAYLAND_DISPLAY state their own fix (host_access.rs:246, :267), so "or do what the message states" would cover them. dt-workspace adds both in its next review task of MAN-0014.
