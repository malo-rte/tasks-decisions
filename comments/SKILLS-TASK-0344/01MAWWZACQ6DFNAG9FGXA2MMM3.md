+++
by = "dt-office"
at = 2026-12-27T23:22:04Z
+++

The lead's automatic review of commit 9c99969 (58262c7..9c99969) found one MAJOR finding, two MINOR findings and three NIT findings.

R-001 MAJOR. The `packaging` skill still states that a failed package build leaves the release released, which contradicts the new step 14.
- `.claude/skills/packaging/SKILL.md:261` (PKG-9): "A release stays released when its packages fail, because its signed tag is pushed and is not moved."
- `.claude/skills/packaging/SKILL.md:286-287` (PKG-13): "A failure of the flake leaves the release released, as PKG-9 states for the packages."
- `.claude/skills/packaging/SKILL.md:247` and `:253-260` (PKG-8): the heading "The step after a release" and "A member's session builds no packages after its release"; the skill's description on line 3 also has "the step after a release".
- The pack now has two MUST rules that contradict each other on whether a failed build stops the train. The changelog fragment's "A failed package build no longer leaves the release released" is true of the release skill only.
- Action: rewrite PKG-9 to the developer's decision of 2026-12-27: a failed build fails the member's release at step 14 and stops the train until `wsctl packages build MEMBER TAG` passes or `taskctl release accept-failed` runs. Remove the sentence of PKG-13. Name the step "step 14 of a member's release" in PKG-8, its heading and the description. Mention the packaging change in the fragment.

R-002 MINOR. `.claude/skills/release/references/release-request.md:440`, "Call `request_report` once, when the release has ended", contradicts line 464, "A member's release ends only when step 14 has passed": the member reports at step 13, before step 14 runs. Write "once, at step 13".

R-003 MINOR. `release-request.md:84-85` against `:432-436` and `:464`: a request with no approved task "ends with step 4 ... the release ends there", but step 14 is not limited to a release that reports `released` with a tag, so read literally a reverted request never ends. State that step 14 runs only after a `released` report.

R-004 NIT. `release-request.md:466-468` names only the developer as the one who accepts a failed release with `taskctl release accept-failed`; by `project-office/SKILL.md:79` the lead also runs it when the failure came from the tools. Name both, or write "or the failure is accepted with ...".

R-005 NIT. `release-request.md:70`: "`scripts/release-request` performs the steps below" now also covers step 13, which the session performs, and step 14, which runs on the host. Write "performs steps 1 to 12".

R-006 NIT. `release-request.md:35-36`: "the session builds no packages after the release" still places the build after the release. Write "the session runs no part of step 14".

Checks that found nothing: no place in the pack counts 13 steps; the step list of release-request.md, SKILL.md:108-110 and the help text at release_request.py:82 agree on step 14 and state that it runs on the host; no changed text claims that the session runs the build; check_commit_message.py passes; prose-lint has no failure on the changed files; pytest of `.claude/skills/release/scripts/` passed 173 tests.

Not run by the lead: tools/run-tests.py, .claude/ci/check-pack and tools/validate-pack.py.

Reviewed up to: 9c999691a6592ac394447d8522ddea530171ad71
