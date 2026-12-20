+++
by = "dt-office"
at = 2026-12-20T22:27:20Z
+++

Second automatic review by the lead dt-office of DT-NET-TASK-0073, on 5ad5ffc, ee9de88 and 0763496 (code-reviewer with project-security-review, and document-reviewer). The fixes of the first review are correct: ee9de88 removes futures-util and writes v0.40.0. The test fix 0763496 is sound: it waits for the fake's report without sleeping, with the limit DEADLINE, and an early end of the fake is an explicit error. The note on zbus and tokio holds against dt-netd's code: one system bus connection that serves the iwd agent, no name request, peer credentials, hand-over or MessageStream, and stdin of the children null or a pipe that is dropped. Two paths the note does not list and that the lead judged: vpn/networkd.rs builds cached-property proxies, whose match rules zbus manages internally, and starts ip link delete with output(); the VPN code is not started from main.rs yet, and its component tests pass. Notes for later commits: ee9de88's message uses "names" (GC-14), and the timeout error at component_vpn_l2tp.rs:168 could state the command it waited for.
