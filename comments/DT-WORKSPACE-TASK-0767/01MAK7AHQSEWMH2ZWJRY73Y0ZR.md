+++
by = "dt-office"
at = 2026-12-24T05:10:33Z
+++

Second automatic review of DT-WORKSPACE-TASK-0767, fix commit 821294a0 (79bf05b2..821294a0), by a fresh code-reviewer agent with project-security-review. The three MINOR findings of the first review are fixed: the documents describe the column by its parts and no longer as what a purge frees; an unreadable folder makes the size unknown (allocated_readable), while allocated, which wsctl clean --purge uses, keeps its old behaviour; a component test with a fake podman covers five outcomes of podman volume inspect. The podman start has no security finding. Both NITs are fixed.

The office's decision on the volumes, settled here: the reviewer noted that the column still counts every persist volume of the containers, such as cargo-registry, cargo-git, rustup and nix-store, which hold downloads and toolchains, not only cargo-target. The developer's decision of 2026-12-23 was "build mount, persist volumes and build/", so the column keeps every persist volume of the containers, as 821294a0 does, and leaves out only the volumes of services. My earlier wording "only the persist volumes of build output" was narrower than the developer's decision; the code is right. What remains is that the documents state it:

1. MINOR. REQ-MUX-266 (REQ-0019 lines 1997-2000), DES-0029 (lines 1694-1698), MAN-0014 (lines 6057-6060) and the changelog fragment call the sum "build output" without stating that the persist volumes of the containers also hold downloads, toolchains and the Nix store. State that the column counts every persist volume of the member's containers, with those kinds as examples, and no volume of a service.

2. MINOR. REQ-0019 line 2388: the verification row of REQ-MUX-266 still states "each persist volume of its project file", and the row and the traceability row at line 2629 miss the new tests a_folder_that_cannot_be_read_has_no_size, a_folder_that_cannot_be_read_makes_the_readable_size_fail and the four tests of tui/wsmux/tests/component_wsmux_build_size.rs, so the requirement's parts on an unreadable folder and on podman volume inspect trace to no test. Correct the sentence and add the tests to both rows.

NIT: the two tests of a folder of mode 0000 (build_output.rs:1036, build_size.rs:362) return as a pass when run as root; write the reason to the test's log or stderr, so the report shows that the check did not run (TST-32).

Not run: the build and the tests; the clone lacks the git dependencies.

Reviewed up to: 821294a0ffca2e2385b1b0f33187df1931bf9697
