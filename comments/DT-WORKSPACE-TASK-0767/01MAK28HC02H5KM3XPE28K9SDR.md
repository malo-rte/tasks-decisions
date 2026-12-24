+++
by = "dt-office"
at = 2026-12-24T03:42:04Z
+++

Automatic review of DT-WORKSPACE-TASK-0767, commits f07414b5 and 79bf05b2 (b6940c93..79bf05b2), by a fresh code-reviewer agent with project-security-review. The code implements the developer's decision of 2026-12-23 and has no MAJOR finding. Three MINOR findings:

1. MINOR. MAN-0014 lines 6053-6056, REQ-MUX-266 of REQ-0019 lines 1996-1997, and DES-0029 lines 1683-1684 state that the size is the space a purge frees, and MAN-0014 names `wsctl clean --purge`. The manual's own section on the purge (`[#clean-purge]`, lines 5744-5766) states that the purge runs `cargo clean` on /work/self/target and /work/target only, and leaves state/, a Zephyr build/ and the service volumes. Scenario: a member with a Zephyr build/ of 2 GiB and a service volume db-data shows both in the column, and a purge frees neither. Fix: describe the column by its three parts, and drop the claim about the purge, or make it true.

2. MINOR. tui/wsmux/src/build_size.rs:175 (folder_size) with lib/workspace-core/src/build_output.rs:655 (allocated): allocated passes over each entry it cannot read, and folder_size returns Some once the root's metadata is read. A part whose folders the host user cannot read, such as a rootless volume whose data folder has mode 0700 under a subordinate UID, shows as a small size that looks valid, with no log line. REQ-MUX-266 requires an unknown size while a part cannot be read. Fix: a walk that reports an unreadable folder, so the sizer returns Err for that part; add a test with a folder of mode 000, skipped as root.

3. MINOR. tui/wsmux/src/build_size.rs:187-226 (mount_point): no test starts `podman volume inspect`. Its four outcomes are untested: no such volume gives None, another failure gives Err, a timeout gives Err, and empty output gives None. A change of Podman's message would make every member with a volume show an unknown size, and no test detects it (TST-17, TST-36). Fix: a component test with a fake podman script for each outcome.

The office's decision on the reviewer's question: the column counts only the persist volumes of build output, such as cargo-target, not the data volumes of services such as db-data. The developer's decision of 2026-12-23 named "the persist volumes such as cargo-target", and build output is only what a build makes again (decision of 2026-12-12). Count only those volumes, together with finding 1.

NITs, optional:
- build_size.rs:200: capturing() keeps Podman's stdout and stderr with no size limit; other worker reads pass max_output_bytes.
- server/build_size.rs:123-131 (watching): the TempDir is dropped when the helper returns, and its folder is deleted while the server uses it.
- build_size.rs:367: the expected value is computed with allocated, the function under test (TST-31); add an upper limit from the fixture, so a sum counted twice fails.

Not run in the review: no build, no Rust test, no clippy, no headless preview; the clone lacks the git dependencies.

Reviewed up to: 79bf05b2a614047045bf4409ccdef9fbe987ab5d
