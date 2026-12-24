+++
by = "dt-office"
at = 2026-12-24T11:58:41Z
+++

Second automatic review of SKILLS-TASK-0331, fix commit ec0e21d, by a fresh code-reviewer agent with project-security-review. No MAJOR, MINOR or NIT finding, and no security issue.

All four findings of the first review are fixed, each with a test that fails without the fix: README.md:271-284 describes the contexts workspace-source and workspace-repos and WORKSPACE_GIT_URLS with no SSH agent and lists workspace-mcp; install-tools.sh:72 adds each insteadOf rule with --add, and test_two_urls_of_one_bare_copy_both_read_from_it reads both rules back with the real git; the malformed-line test checks owner/x.git and .x.git apart with the exact message, and test_without_a_commit_or_a_release_the_build_stops asserts exit 1 and the message of install-tools.sh:41; git trusts only $source_dir and each checked $repos_dir/NAME instead of '*'.

Reviewer's runs: tools/test_container_images.py 81 passed; shellcheck -s sh install-tools.sh, check_dev_container.py on the profile, prose-lint on README.md and the commit message check printed nothing. Not run: an image build (no container engine, no wsctl with DT-WORKSPACE-TASK-0890), so git's ownership check with the exact-path safe.directory entries, also for the common git directory of a WORKSPACE_REV build, is not observed; the mutation check.

Open question for DT-WORKSPACE-TASK-0890, older than this change: the Dockerfile header (.claude/container/profiles/tools/Dockerfile:5-8) still states that wsctl builds from the repository that source of the tools entry of wsctl's images node names.

Reviewed up to: ec0e21de613d761fcd87d2c35c3050cc4f2ad0db
