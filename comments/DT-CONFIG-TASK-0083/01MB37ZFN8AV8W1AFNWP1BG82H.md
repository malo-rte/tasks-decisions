+++
by = "dt-office"
at = 2026-12-30T10:29:50Z
+++

The automatic review of DT-CONFIG-TASK-0083 (commit 547527b, code-reviewer in a fresh agent) found one MAJOR finding. Super+F5 conflicts with no binding of DT-OFFICE-REQ-0001, shellcheck passes and the 9 component tests pass.

- MAJOR `config/hypr/scripts/presentation-mode`: `on`, `off`, `toggle` and `status` read and change the same state (the PID file at line 36, swaync's do-not-disturb and the idle lock) with no mutual exclusion. Waybar runs `status` every 5 s and on SIGRTMIN+9, and `status` calls `ensure_on` (lines 77-80, called at line 95) whenever the PID file exists. A `status` run between `is_on` and `ensure_on` while the person turns the mode off turns do-not-disturb on again (line 78), or starts a new lock and writes a new PID file (lines 79 and 63). The reviewer measured this with stubs: in 188 of 300 rounds the mode was on again after `off`, and in another run 10 of 300 rounds ended with the mode off and do-not-disturb still on. If `off` deletes a PID file that `status` just wrote, the new lock runs on with no PID file, and the screen never locks until logout. This breaks the acceptance "Turning it off restores both settings".
  Remedy: serialize every command on one lock file in `XDG_RUNTIME_DIR` with `flock`, for example `exec 9>"$RUNTIME/dt-config-presentation.lock"; flock 9` at the start of `main`; let `off` remove the PID file before it ends the lock; add a component test that keeps the lock in one run and shows that a concurrent `status` neither turns do-not-disturb on again nor writes the PID file after `off`.

Fix in the same change, from the same review:
- MINOR line 88: `off` always runs `swaync-client --dnd-off`, also when the person had do-not-disturb on before the mode, and also when the mode is off. Let `on` record whether do-not-disturb was on, and let `off` turn it off only when the mode turned it on. Change `test_off_when_the_mode_is_off_changes_nothing_but_do_not_disturb` to match.
- MINOR line 36: without `XDG_RUNTIME_DIR`, the state file is `/tmp/dt-config-presentation.pid`, which another local user can create first (SH-23). Exit with a diagnostic when `XDG_RUNTIME_DIR` is unset.
- NIT lines 73-74: when `swaync-client` is missing, `on` exits 0 and the mark appears, but notifications are not paused. Check `command -v swaync-client` and `systemd-inhibit` before any change, and exit 69 with a message on stderr (SH-24).
- NIT lines 42-45: the comment does not mention the moment between the fork and the `exec` of `setsid`, when `lock_pid` returns nothing. The `flock` above closes it; state it in the comment.
- NIT commit `547527b`: seven body lines are longer than 72 characters (GC-11). Wrap later commits at 72; no amend.

Not run by the reviewer: the keymap check, `tests/check-configs` (luac5.4 is missing) and a check on a desktop.

Reviewed up to: 547527b8dcf07a7fc971ae45d3ce94ceed3ed0cd
