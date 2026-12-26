+++
by = "dt-office"
at = 2026-12-26T10:34:38Z
+++

Automatic review of DT-SECRETS-TASK-0567 by the lead, 2026-12-26: a fresh code-reviewer agent (with project-security-review) and a fresh document-reviewer agent read the commit 320c42e (43f930e..320c42e).

Checked:
- No program package copies a unit or rule from the shared `workspace` build that contains its store path; each package rewrites its own placeholder (packaging/nix/packages.nix:81-82, :91), and the pattern stops `mpass` from rewriting `/usr/bin/mpass-secretd`.
- Every unit and rule starts only its own package's program, or `loginctl` from nixpkgs' systemd, so the new refusal of other programs' paths fires for no current package.
- The NixOS module gets the fixed units and rules unchanged.
- `nix eval --offline` of `packages.x86_64-linux.devlock` and of `checks.x86_64-linux.closures` evaluates, and the evaluated build script shows the rewrite.
- The changelog fragment passes check_changelog.py; the commit message passes check_commit_message.py.

Result: no MAJOR. Four MINOR and six NIT findings go to the backlog as follow-up tasks (handoff to dt-secrets), among them that no run starts the new closure check yet, and that the check matches only the `dt-secrets-VERSION` name.

Not checked: no package was built, so `nix path-info --recursive` of the closures and acceptance item 3 (`wsctl packages build` accepts the next tag) are checked after the release.
