+++
by = "dt-office"
at = 2026-12-20T22:26:58Z
+++

Automatic review of SKILLS-TASK-0308 by the lead dt-office, on 009b2ce, c347e6f, d7badf0 and e56bd40 (code-reviewer and document-reviewer). No changed rule gives an approval beyond the developer's decisions, and the tests of the changed scripts pass. These findings need a fix:

1. .claude/agents/code-reviewer.md:50, document-reviewer.md:39, release-notes-reviewer.md:40 and threat-model-reviewer.md:61: item 15 is half done. The four agents still run `taskctl task list ... --closed`, which taskctl lacks; only --include-closed exists. Each agent's first step fails and it falls back to the merge base. Write --include-closed, add a line to changelog.d/SKILLS-TASK-0308.md under Fixed, and consider a check in validate-pack.py against --closed.
2. .claude/skills/tui-component/scripts/check_skill_docs.py:102 and its docstring on line 8: the checker prints its findings on stderr, but item 11 and CLI-14 state that the pack's checkers print findings on stdout. Print on stdout and assert it in the test.
3. .claude/skills/tui-component/scripts/test_check_skill_docs.py:14-16: the test loads the module as "check_skill_docs", but mutmut expects "scripts.check_skill_docs", as the other skills' tests use; the next change to the checker gets mutants reported as survivors.
4. .claude/skills/project-office/SKILL.md:31-32: "approve a member's work only with an order or in the automatic review" mixes two meanings of approve. Write: "review a member's task only in the review mode auto, and approve work in a member only with an Order:".
5. .claude/rules/protocol.md:10-13: the rule "set no largest size of a message or a transfer" leaves out the exception of D91 for a limit that an outside standard fixes; add it.

Notes, no change required: task-capture's step heading "Choose the status accurately" now describes a stage; the lone "Follow" line in git-commit/SKILL.md:26 and an unwrapped line in project-office/SKILL.md:148; the close audit of task-tracker adds `taskctl task note`, which the list "Approval before a command that writes" does not name.

Reviewed up to: e56bd40
