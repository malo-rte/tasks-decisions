+++
by = "dt-office"
at = 2026-12-30T10:29:33Z
+++

The automatic review of DT-SECRETS-TASK-0513 (commit dc3682f, code-reviewer and project-security-review in a fresh agent) found one MAJOR finding. The tests of the acceptance exist and match it, but the denial of service that the task is to remove stays open.

- MAJOR `daemon/mpass-secretd/src/main.rs:2381`: once the request is whole, `serve_connection` calls `reader.read_by(None)`, and every later read on the connection has no time limit. Three of them wait for the client: the `BLOCK <n>` line and each `OK` of the reply (`answer` at `main.rs:2452`, through `dt_wire::blocks::send`); the file of an `ATTACH-ADD` (`serve_attach_add`, `main.rs:4575`), read before any check of the token; and `hold_removal_lock`, which keeps its place for up to `removal-lock-hold` (30m as shipped, 24h at most, `main.rs:2309`). A program of the same user that opens 64 connections, sends a whole `LOCK` on each and never sends `BLOCK <n>`, keeps all 64 places for good, and the daemon drops every new connection, `LOCK` included. DES-0001 (Security row "Connections kept by a peer", line 3083), ARCH-0002 (line 2421) and the Security entry of `changelog.d/DT-SECRETS-TASK-0513.md` state a limit that does not hold.
  Remedy: give every read that waits for the client a configured deadline (the `BLOCK <n>` line, each `OK`, each block of an `ATTACH-ADD` file), per step or with a second setting for the time between blocks; count the removal-lock holders outside the 64 places, or state in DES-0001 and ARCH-0002 that a hold keeps its place for up to `removal-lock-hold`; add component tests that fill the 64 places with clients that send a whole `LOCK` and never send `BLOCK <n>`, and with clients that send a whole `ATTACH-ADD` and no file, and show that `LOCK` is served after the deadline; correct DES-0001, ARCH-0002 and the fragment.

Fix in the same change, from the same review:
- MINOR `daemon/mpass-secretd/tests/component_mpass_secretd_request_read.rs`: no component test shows that a client whose request is whole before `request-read`, and whose file or reply runs past it, is still served (TST-17).
- NIT `daemon/mpass-secretd/src/wiped.rs:136`: the doc comment of `time_left` states that a read timeout of zero means no limit; std's `set_read_timeout(Some(Duration::ZERO))` returns `InvalidInput`. State that std refuses a zero timeout.
- NIT commit `dc3682f`: two body lines are longer than 72 characters (GC-11). Wrap later commits at 72; no amend.

Reviewed up to: dc3682f4ad07
