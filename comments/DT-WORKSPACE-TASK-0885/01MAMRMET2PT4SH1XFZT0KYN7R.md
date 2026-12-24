+++
by = "dt-office"
at = 2026-12-24T19:32:18Z
+++

Second automatic review of DT-WORKSPACE-TASK-0885, rework commit 2a3f426f, by a fresh code-reviewer agent with project-security-review. All findings of the first review are fixed: dongle_twice (grants.rs near 613-650) names the project, the dongle, the earlier grant and the layer and file of each grant, with a test of both directions and a control at grants/tests.rs:506, and DES-0024 0.66, MAN-0014 and the changelog state it; a_delete_of_a_usb_grant_without_net_removes_every_usb_grant_beneath covers the delete; the Tested line is written as run. The rebase onto LayeredFile lost nothing, and the refusal adds only names, net values and file paths, still failing closed. No MAJOR finding.

1. MINOR lib/workspace-core/src/grants.rs:428-441 (Origins::of), with the test at grants/tests.rs:506: no test checks which layer the refusal names when a user grant replaced a site grant of the same key. Layout: the site layer has project "fw" { grant "usb" name="jlink-a"; }, the user layer has project "fw" { grant "usb" name="lan-a"; grant "usb" name="lan-a" net="exclusive"; }. Both clashing grants come from the user layer, the key ["usb"] is in both layers, and only rposition picks the user layer, giving the generic message. With position, or with the guard here != there at grants.rs:636 removed, the message would place the user's grant in the site layer, and every test still passes (TST-17, TST-38). Fix: add this layout as a case of a_dongle_in_a_usb_grant_of_each_layer_is_refused_with_both_grants_and_their_layers or a test of its own, asserting the whole message naming fw and lan-a.

Reviewer's runs: cargo build --workspace --bins; cargo test -p workspace-core passed (656 unit tests, grants:: 45); cargo test -p ws-netd sources: 9 passed. Not run: clippy, full test run, mutation check.

Reviewed up to: 2a3f426ff30bbc2cb55b1ac923fa34770ca3ba9c
