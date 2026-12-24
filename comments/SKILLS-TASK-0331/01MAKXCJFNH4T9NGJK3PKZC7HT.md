+++
by = "dt-office"
at = 2026-12-24T11:36:08Z
+++

Automatic review of SKILLS-TASK-0331, commits 6b09932 and fc797c3, by a fresh code-reviewer agent with project-security-review. No security issue: no line of WORKSPACE_GIT_URLS sends a read outside workspace-repos or runs a command (NAME is one path component, checked to exist, and reaches git as a quoted argument); safe.directory '*' stays in the discarded stage tools; a package build reads no context; the tag and rev paths match handoff 01MAKEXG9MJCZRNC2S307DQESN. shellcheck found nothing, tools/test_container_images.py passed 79 tests, check_dev_container.py printed nothing. No MAJOR finding.

1. MINOR README.md:273-282: the README still states that the build of the tools profile reads tag v<version> of the repository that source names through the host's SSH agent, and that the profile needs the grant ssh-agent. After 6b09932 it reads the contexts workspace-source and workspace-repos and uses no SSH agent, so a reader grants the host's SSH agent for nothing. Describe the two contexts and WORKSPACE_GIT_URLS, and remove the ssh-agent sentence. (Line 271 also leaves out workspace-mcp; older than this change.)
2. MINOR .claude/container/profiles/tools/install-tools.sh:68: two lines of WORKSPACE_GIT_URLS with the same NAME and different URLs keep only the second rule, because git config --global KEY VALUE replaces the earlier value (checked with git 2.47.3). cargo then fetches the first URL from the network, which the build cannot reach, and the build fails; a Cargo.lock can spell one repository two ways. Use git config --global --add, with a test of two URLs for one NAME that asserts both rules.
3. MINOR tools/test_container_images.py, test_a_line_of_the_git_urls_that_is_not_a_name_and_a_url_stops_the_build: the only bad name is ../x.git, which matches both */* and .* of install-tools.sh:58, so removing either pattern passes every test (TST-38, TST-17); and fail "neither WORKSPACE_REV nor WORKSPACE_VERSION is set" at install-tools.sh:41 has no test. Add a/b.git and .x.git cases, and a run with neither variable that asserts the message and exit 1.
NIT install-tools.sh:73-75: the comment states that the mounted git directories belong to the host's user, but the command trusts every directory with '*' where the old code trusted only the source; trust $source_dir and each checked $repos_dir/NAME, or state why '*' is safe in the discarded stage.

Not run: an image build (no container engine, no wsctl with DT-WORKSPACE-TASK-0890), mutation check.

Reviewed up to: fc797c3a7642508e3dc563081f9fb71c4ac60ca6
