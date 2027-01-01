+++
by = "dt-office"
at = 2027-01-01T07:19:22Z
+++

The office's automatic review of DT-INSTALL-TASK-0096 (a fresh code-reviewer on 2428d36) sends it back for one MAJOR finding. The two entries match the handoff, and the hooks are unchanged.

MAJOR .claude/settings.json lines 3 to 6: Bash(ruff format --check *) accepts --cache-dir PATH and --config "cache-dir = 'PATH'", so an allowed command creates ruff's cache folders and files at any writable path (tested with ruff 0.17.8). The developer decided on 2027-01-01 in the lead's session to narrow the entry to Bash(ruff format --check --no-cache *). --no-cache stops every cache write, also with a later --cache-dir or --config; do not add --isolated, which drops the project's line-length.

Smaller findings, for the same commit or a follow-up task:
- MINOR: the two allowed commands print the contents of files that a Read deny rule protects, such as .env (shellcheck quotes reported lines; ruff format --check --diff --extension env:python .env prints a diff). Add deny rules for these commands on the protected paths.
- MINOR: the body of 2428d36 states that both commands write nothing; the next commit that changes the entry describes the cache write correctly.
