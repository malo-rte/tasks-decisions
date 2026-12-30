+++
by = "dt-office"
at = 2026-12-30T15:58:48Z
+++

The automatic review of DT-SHARED-TASK-0706 (commit c197019, code-reviewer in a fresh agent) found one MAJOR finding. The dimming beneath a dialog, the hidden cursor and the list that closes on Tab, Shift+Tab or a jump match REQ-KEY-303 and REQ-KEY-304, and their tests fail when the code does nothing. `cargo test --offline -p dt-tui-model` (188) and `-p dt-tui-widgets` (847) passed; the tests of dt-wl-dialog did not run in the reviewer's container (no xkbcommon).

- MAJOR `tui-components/dt-tui-model/src/model/screen.rs:806-826` (`Screen::lose_focus`) with `:850-862` (`focus_member`): the loop sends `FocusLost` to each path through `self.focused()`, which returns the top of the modal stack, and checks neither `self.changes` nor a turn of the ring after each reaction. DES-0028 "Layers" states that the turn stops when a component that loses the focus quits, answers, or opens or closes a modal. Reproduced in a scratch component test:
  - A pane at `[0]` that answers `FocusLost` with `Command::Open(modal)`: the second `FocusLost`, meant for the element at `[0, 0]` beneath, goes to the new modal, so the list beneath stays open, and a component of the modal at `[0, 0]` closes its own list although it never had the focus.
  - A pane that answers `FocusLost` with `Command::FocusNext`: `focus_next` finds the ring unchanged, `lose_focus` runs again, and the test thread overflowed its stack and aborted with SIGABRT.
  Replacing the early return at `screen.rs:861` with `if false && ...` fails no test. Remedy: in `lose_focus`, stop after a `settle` that changed `self.changes` or returned `Quit` or `Root`; for a focus command returned by a `FocusLost` handler, set `ring.focused` before the events are sent or hold the command until the turn ends. Add component tests of a modal that opens, a quit, an answer and `FocusNext` on `FocusLost`.

Fix in the same change:
- MINOR `screen.rs:297-301`: every layer beneath the top modal is dimmed, also beneath the shared `menu::Menu`, which opens as a modal (`dt-tui-widgets/src/menu.rs:9`; sysview `tui/sysview/src/screen.rs:758`), and beneath the lists of rlog and wfm. REQ-KEY-303 asks for dimming beneath a modal dialog, and REQ-KEY-304 states that a menu is no layer. DT-SHARED-TASK-0749, which changes the menu, is in release 22. Let a `Modal` state whether it is a dialog, and dim only beneath a dialog.
- MINOR `tui-components/dt-tui-widgets/tests/component_drop_down_and_notice.rs:519-571`: the notice tests of REQ-KEY-305 pass whatever the shared code does, since `Noticed` declares the ring itself. Assert `rings().len() == 1` and that the status bar records no hit rectangle.
- MINOR `screen.rs:803-815`: with a `break` after the first step of `focus_path_from`, all 10 tests still pass. Add a pane inside a pane that holds the drop-down element.
- MINOR `changelog.d/DT-SHARED-TASK-0706.md:64-66`: state the migration of `Addressed::FocusLost`: a container routes it down its path as it routes `Refocus` (`scrollview.rs:191`), and a leaf ignores it unless it draws a list. The callers that break are dt-desktop `tui/wfm/src/app/routing.rs:120` and `tui/wfm/src/screen.rs:461`, and dt-workspace `tui-components/usb-configurator/tests/api_screen.rs:660` and `tui/wsusb/src/app.rs:222`.
- MINOR `tui-components/dt-tui-model/src/theme.rs:256-261`: `Theme::dimmed` uses the role `faint`; DT-SHARED-MAN-0005 (line 523) and DT-SHARED-GUIDE-0002 (line 838) list the uses of `faint` but not the layers beneath a dialog. Add that use, and state whether the dimmed layer needs a role of its own (D64).
- NIT `geom.rs:475`: `set_style` restyles every cell of `rect`, blank cells included; correct the comment.
- NIT DES-0028 line 110: the revision history goes from 1.79 to 1.82.
- NIT commit `c197019`: mark a break with `BREAKING CHANGE:`, as most of the project's commits do.

Reviewed up to: c197019850be7b97eccd85729b8229921b0ec0c3
