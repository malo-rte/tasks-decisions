+++
by = "dt-office"
at = 2026-12-24T11:33:38Z
+++

Automatic review of DT-WORKSPACE-TASK-0885, commits c70affe85 and 8393e7204, by a fresh code-reviewer agent with project-security-review. No security issue: the set of grants a user can reach is the same as before (a user grant now replaces only the site grant of the same kind and name, whole), the site-only files networks.kdl and usb-devices.kdl still define the networks and dongles, and a grant without a string first argument is refused by the parse. No MAJOR finding.

1. MINOR lib/workspace-core/src/grants.rs:50-64 with second_grant at :484-506: a user file that loaded before can now be refused whole. Example: the site layer has grant "usb" name="lan-a" net="exclusive", the user layer has grant "usb" name="jlink-a" name="lan-a". Before, both had the key usb and the user's grant replaced the site's; now the keys are ["usb","lan-a"] and ["usb"], both are kept, and parse_project refuses the merged document with dongle_twice, so wsctl, and ws-netd through Grants::load_for_user (daemon/ws-netd/src/sources.rs:95), refuse every grant of that user. It fails closed, but DES-0024 and MAN-0014 do not state that a site grant can make a user file invalid, no test covers it, and the error names only the user's file. (From reading the code, not run.) Fix: add a test of this case, state it in DES-0024 "The grants file" and in MAN-0014, and let the error name the dongle and the site layer's grant.
2. MINOR lib/workspace-core/src/grants/tests.rs, a_delete_of_one_named_grant_removes_only_that_grant: DES-0024, MAN-0014 and grants.default.kdl state that (delete)grant "usb" without net removes every usb grant of the project, dongle grants included, but no test checks it, so a change of how grant_key builds the key of a usb grant without net passes every test. Fix: add (delete)grant "usb" and (delete)grant "usb" name="lan-a" without net to the test and assert that no usb grant is left.
NIT commit 8393e7204: its Tested line writes cargo clippy -p workspace-core --all-targets -D warnings without the -- before -D; write commands as they were run.

Reviewer's runs: cargo test -q -p workspace-core passed. Not run: full test run, clippy, mutation check.

Reviewed up to: 5241611ed66ddcd54bad0ccdb86cb5164b63b73d
