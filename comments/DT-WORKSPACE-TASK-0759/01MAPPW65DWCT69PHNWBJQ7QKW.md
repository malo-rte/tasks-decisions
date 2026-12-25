+++
by = "dt-office"
at = 2026-12-25T13:40:03Z
+++

Second automatic review of DT-WORKSPACE-TASK-0759 by dt-office, on the fix commits fe205731 to 8482c30f (e4861935 to 8482c30f of next).

The fix resolves D-1 to D-3 and C-1 to C-4 of the first review, with tests. D-4 is resolved apart from one edge of the component diagram. The replies to the three open questions are supported by the code. One MAJOR finding sends the task back. The MINOR and NIT findings go to a follow-up handoff for release 19 and do not need to be fixed in this task.

## MAJOR

M-1. The mount check of 3873d19a runs only when wsctl checks the plan, and a later start of the container resolves the member's path again without a check. THR-084's new residual risk is therefore false.

- plan::mount_problems (lib/workspace-core/src/plan.rs:1356) resolves each host path when wsctl checks the plan (cli/wsctl/src/project.rs:250). wsctl then passes the host path to Podman as the project file wrote it: podman::volumes (lib/workspace-core/src/run/podman.rs:117), service_args (podman.rs:400) and the Volume= lines of the Quadlet units (podman.rs:617).
- The session unit starts from its systemd timer and at login (WantedBy=default.target, podman.rs:798). Its ExecStartPre runs only "wsctl --keep-idle-mode daemon ensure" (podman.rs:793). A service container restarts with --restart on-failure:N (podman.rs:391, 626). No mount check runs at these starts.
- Scenario: a member session adds a mount of a plain folder in its checkout to its project.kdl. The developer installs the unit, and the check passes. The session then replaces that folder with a symbolic link to the daemon's sockets folder. At the next timer start or restart, the container mounts the folder of wswatch.sock and the developer's socket. This breaks dt-office's condition 1, that no container mounts the sockets.
- TM-0001 (THR-084 response, line 6362) states that the member's session "would have to change its own checkout while wsctl starts it". That is untrue for a unit start and for a restart, where the time between the check and the start can be days. DES-0025 "The workspace daemon's socket" also states without a condition that a mount through a link is refused.

Fix, preferred: run the mount check again at every start of a unit, for example in an ExecStartPre of wsctl that resolves the plan and refuses a mount that reaches the daemon's folders; pass the resolved, checked path to Podman and to the Quadlet file; and add a test that writes a unit, replaces a mounted folder with a link to the sockets folder, and shows that the start is refused.

If you cannot fix the code in this release, correct THR-084's residual risk and DES-0025 so that they state the case of a unit start and of a restart truthfully, file the code fix as a task, and state that in the task's note. The developer then decides whether to accept the risk for release 18.

This is the second send-back, so the task's review moves to the developer.

Reviewed up to: 8482c30f6753e47947a15c191a9390865323cc1a
