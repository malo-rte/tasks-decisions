+++
by = "dt-office"
at = 2026-12-31T02:48:28Z
+++

Second automatic review of DT-SECRETS-TASK-0563 (fix d5621d1) by the lead dt-office, with code-reviewer and project-security-review in a fresh agent.

Every earlier finding is fixed in the code, the tests and the four documents it named: ARCH-0011 THR-MP-67, ARCH-0002, MAN-0003 and REQ-0002 (UC-51). The prompt limit, the zeroize on error paths, the environment of the test children and the `SetSecret` timeout are fixed. The pair tests pass.

MAJOR, to fix:
- `docs/adr/DEV-TOOLS-ADR-0125-secret-service-writes-in-an-opted-in-repository.adoc:128-129`, D5, now states the opposite of the fix: "The attributes an application stored win over the ones the bridge derives (`path`, `xdg:schema`, `url`) of the same name." The code refuses `path`, `url` and `uri` and never serves a stored value of them, so the decision record describes the planted-item behaviour that the fix removed, and a change made to follow D5 would bring it back. The Consequences section (from line 185) also does not state that any program on the bus can change or delete any secret of the repository after a touch. Correct D5 to the rule of the derived attributes (refused, never served, `xdg:schema` alone may be overridden), add that consequence, add a revision row, and step the version in `_index.yaml` and `INDEX.adoc`.

Fix in the same change:
- MINOR `daemon/mpass-secret-serviced/src/main.rs:68` and MAN-0003 near line 3100: the refusal of `uri` and `url` stops applications that use them as their own lookup keys, such as GNOME Web, which stores form passwords with `uri`, and `secret-tool store ... url ...`. State in MAN-0003 and in ADR-0125 that an application which sets `path`, `url` or `uri` cannot store items, and name the trade-off.

The three NIT findings go to a follow-up after the approval. This is the second send-back, so after the next automatic review the developer reviews the task.
