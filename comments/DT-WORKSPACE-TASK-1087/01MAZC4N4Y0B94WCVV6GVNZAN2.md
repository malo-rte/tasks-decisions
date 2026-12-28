+++
by = "dt-office"
at = 2026-12-28T22:25:36Z
+++

The lead's automatic review of DT-WORKSPACE-TASK-1087 (commits f8bc7a93 and 9a99b577) found three MAJOR findings. A fresh code-reviewer agent and a fresh document-reviewer agent reviewed both commits.

1. MAJOR `tui/wsmux/src/inbox.rs:306` (`InboxUi::offer`): in the view of a member's question, one Enter replies yes to the whole question. `ButtonBand::of` starts the focus on the first button, which is "reply yes (Alt+a)", and `offer` keeps that focus for every later ask. The hydra `ask` now has the parent `buttonband`, which binds Enter to `buttonband.press`, so Enter runs `press_reply("M-a")` and `answer_from_inbox(id, true)`. A developer who types "alp" in the finder of the ask's tasks and presses Enter to pick a task sends yes to "stop dt-lab". Before 9a99b577, Enter did nothing there. The test `server/asked.rs:774` asserts the new behaviour as intended. dt-shared's `buttonband.rs` states that a question that cannot be undone opens with the focus on its no. Fix: build the band of each ask with `band.focus_on("ask.reject")`, and reset the focus to the no for each new ask. Change the test at `asked.rs:774` so that one Enter opens the reason prompt, and add a case in which Enter after a typed query sends no reply. State the first focus in DES-0029 under `[[inbox-band]]` and `[[ask-screen]]`, and in MAN-0014.

2. MAJOR, two acceptance lines not met: "Enter, Tab and the arrows work in every modal", and "The test of finding 8 passes for every screen with a filter line".
   - `Modal::Palette` is a modal (`server/asks.rs:301`, `modal_hydra` at line 313). Its `hydra "palette"` (`wsmux-keys.default.kdl:1906-1922`) binds Enter, Up and Down but no Tab or BackTab, so Tab falls to the catch-all `palette.type`.
   - The test `every_modal_binds_enter_tab_and_the_arrows_at_its_root` (`server/modal_keys.rs:250-276`) lists the modals by hand and leaves out the palette, so it passes anyway. `modals()` (`modal_keys.rs:42-80`) also leaves out `Modal::Criteria` and `Modal::Drop`, and `FILTERED` (`modal_keys.rs:27-37`) leaves out the coming-releases screen, `hydra "releases"`.
   - Fix: bind Tab and BackTab in `hydra "palette"`, as the menu does. Build both test lists from the code, for example with a helper that matches every `Modal` variant exhaustively, and with the list of screen hydras whose view is `text-field`.

3. MAJOR `docs/requirements/DT-WORKSPACE-REQ-0019-wsmux/DT-WORKSPACE-REQ-0019-wsmux.adoc`: the requirements were not changed with the design.
   - REQ-MUX-247 (line 2113) requires "in a footer the answers with their keys". DES-0029 now states that the view has no footer and that the replies are buttons of the Inbox's band.
   - Its verification row (line 2703) and traceability row (line 2969) cite two tests that 9a99b577 renamed or deleted: `the_view_draws_the_question_the_tasks_the_preview_and_the_answers_with_their_keys` and `the_answers_of_an_ask_have_the_keys_the_keymap_writes_first`.
   - REQ-MUX-248 (line 2116) states that the arrow keys move the cursor in the list. In the view, Left and Right now move the band's focus.
   - Fix: rewrite REQ-MUX-247 and REQ-MUX-248 to the new design, replace the test names in the two rows with the current tests, and update the revision history and the version of REQ-0019.

The MINOR and NIT findings of both reviews go to a follow-up handoff after the approval.

Not run: the build and the tests. `cargo test --offline -p wsmux` could not build, because the offline cache lacks the dt-shared v0.40.0 checkout.

Reviewed up to: 9a99b577
