+++
by = "dt-office"
at = 2026-12-24T05:09:55Z
+++

Second automatic review of DT-WORKSPACE-TASK-0761, fix commit 83603b4e (c4b8bc40..83603b4e), by a fresh code-reviewer agent. All three MINOR findings and both NITs of the first review are fixed: the prompts state the pack release from project.kdl and that the session's own messages.md applies where it differs; a reworded opening fails the build in build.rs instead of a panic at initialize; prompts/get refuses a value that is not a string with -32602. Two new MINOR findings concern the build-time check that replaced the panic:

1. MINOR cli/workspace-mcp/src/quoted.rs:44: no automated test calls quoted::check, the function build.rs:31 and :43 call to fail the build; the commit states a wrong opening was tried once by hand. If check returned Ok(()) without reading the rules, every test would pass, and the next pack release that rewords a quoted rule would build and then panic at prompts.rs:141 on the first initialize (TST-38, TST-17). Fix: a unit test that asserts quoted::check(prompts::RULES) == Ok(()), and the exact error sentence for a copy of RULES with the MARK opening reworded and for one where it appears twice.

2. MINOR cli/workspace-mcp/src/quoted.rs:27 with prompts.rs:75, :111, :132, :139: two lists hold the same openings and nothing checks that they agree; build.rs checks only OPENINGS, while prompts::build quotes the openings of each Spec.rules. A later opening used in a Spec but missing from OPENINGS passes the build, and a rewording of it panics at initialize, so every session loses every tool of the server, message_send and request_take included; the expect reason at prompts.rs:139 is then untrue. Fix: derive the checked set from the per-prompt lists in quoted.rs, or a test that every opening of every Spec.rules is in OPENINGS.

Not run: the build and the tests; the clone lacks the git dependencies.

Reviewed up to: 83603b4e98e839158821f70092da233f20c2c927
