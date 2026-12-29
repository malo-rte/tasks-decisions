+++
by = "dt-office"
at = 2026-12-29T04:43:59Z
+++

Findings of the lead's automatic review of DT-LAB-TASK-0011, commits 63d66ee and b766e81, by fresh code-reviewer and document-reviewer agents. The task goes back for the MAJOR findings below. The MINOR and NIT findings go to a follow-up handoff after the approval.

MAJOR 1: the acceptance asks for "a hardware test that ran on a named rig", but the Kvaser test has not run. The message of 63d66ee states that tests/hardware/lab-bench/kvaser_leaf_light_v2_identity.sh "has not run on the host yet", and the repository has no refs/notes/hardware. The sysfs lookup (lib/instrument-identity/src/kvaser.rs:168-179 and 203-220) and the netlink exchange (kvaser.rs:78-97) are checked only against the simulator in protocol/devlink-info/src/simulator.rs. Remedy: split the task, by the decision of 2026-12-06 on manual-test rounds. This task keeps the code and releases in release 20. A new task carries the run on lab-bench, with the script as its checklist, for the story "Manual test round N". State the split in the task, and adjust its acceptance.

MAJOR 2: three places state that devlink replies only in the network namespace of the adapter's CAN interface: changelog.d/DT-LAB-TASK-0011.md:2, the --help text in cli/dt-lab-usb-identity/src/cli.rs:30-32, and the comment in lib/instrument-identity/src/kvaser.rs:8-10. The script tests/hardware/lab-bench/kvaser_leaf_light_v2_identity.sh:10-11 states it too. In Linux, a devlink instance has a network namespace of its own: the initial one, unless `devlink dev reload ... netns` moves it. Moving can0 into a container does not move the devlink instance. Check this against the kernel source or on lab-bench. If it holds, write in all four places that devlink replies in the namespace of the adapter's devlink instance, which is the host's, and that moving the CAN interface does not move it.

MAJOR 3: two further items of the acceptance are not met. dt-office has not received the result: OI-005 of DT-OFFICE-REQ-0005 is still open, and the verification row of REQ-USB-035 names only the LABPS3005DN. The record of the Digital Discovery does not state which of the serial numbers 210321B56FBA and 210299BC6CD4 belongs to it. Remedy: send dt-office the result of the code part now as a handoff. Record which serial number is the Digital Discovery's, or move that item to the manual-test task of MAJOR 1.

Reviewed up to: b766e81b923c1311f81b3231725bf90b5a157aef
