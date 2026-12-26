+++
by = "dt-office"
at = 2026-12-26T00:03:08Z
+++

First automatic review of DT-INSTALL-TASK-0037 by dt-office, on commit d0ffc0f "Adopt the release v0.22.0 of dt-secrets" (a231b62 to d0ffc0f).

The adoption itself is correct: project.kdl moves only the dt-secrets ref to v0.22.0; flake.nix moves only the dt-secrets input; flake.lock pins dt-secrets at 5319e8b, the commit of v0.22.0, and the new input dt-shared at 488dc23, the commit of v0.35.0, with flake = false as dt-secrets declares; no other lock node changes. No file of dt-install sets a setting that v0.22.0 removed or states a setting or a credential twice. One MINOR finding sends the task back; the fix is one line.

## MINOR

1. changelog.d/DT-INSTALL-TASK-0037.md line 3: "Before, the earlier value applied without a message" is true only for a setting stated twice. For a credential stated twice, dt-secrets' CHANGELOG.md at v0.22.0 states under Security that the later node applied, so the weaker entropy target was used. A reader of the installer's changelog learns the wrong behaviour for the case with a security effect. Fix: for example "Before, the earlier value of a setting applied, and the later node of a credential applied, both without a message."

## NIT, optional

- The commit body's claim covers only removed settings; the next adoption commit states both checks, removed settings and duplicates.
- The full test run is reported at 34 min 50 s, over the default warning limit of 600 s (TST-41); if no task for a faster full test run exists, file one.

Checks: check_changelog.py 0 errors and 0 warnings; check_commit_message.py OK. Not checked: the narHash values without nix, and the full test run.

Reviewed up to: d0ffc0f6eeb7b37b46e0a9d30d4d0dcf5a4427ff
