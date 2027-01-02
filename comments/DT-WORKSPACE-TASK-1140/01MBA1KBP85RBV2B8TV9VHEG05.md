+++
by = "dt-office"
at = 2027-01-02T01:53:02Z
+++

Automatic review of DT-WORKSPACE-TASK-1140 (c7ea1a05..e7f37cdb) on 2027-01-02 by a fresh code-reviewer agent, which also checked the documents. Sent back for one MAJOR finding.

MAJOR: Tab in the preview of an ask's view leaves the keys in the ask while the Inbox draws its list as focused. The new Screen::Inbox arm of Server::leave_preview (tui/wsmux/src/server/preview.rs:253-261) calls ui.enter_answer() after BackTab and ui.enter_list() after Tab without checking ui.is_in_ask; both set is_in_ask to false (inbox.rs:378-388). take_preview_keys (preview.rs:290-296) first enters the hydra ask, and nothing enters the hydra again, so the keys stay in ask: typed characters filter the ask's list and Alt+a replies yes to the whole ask, while InboxUi::draw draws the list or the answer field focused. Reached with the shipped keys: Enter with an empty answer on an ask item, a click on the ask's task preview, then Tab or BackTab. Before this commit the keys went back to the ask's view. This breaks the acceptance ("only the part with the keys is drawn focused") and tui-component TUI-2. Remedy: in the Screen::Inbox arm, return the keys to the ask's view when ui.is_in_ask is true; move to the list or the answer field only otherwise. Add a test in server/focus_ring.rs: enter an ask's view, give its preview the keys, press Tab and BackTab, assert screen_keys() is screen::ASK and the ask's view is drawn focused. Add a sentence on the preview of an ask's view to DES-0029 <<focus-ring>>.

While you are there, please also fix these, since they are in the same lines:
- MINOR server/inbox.rs:171 and server.rs:1410: no test asserts the focus after the Inbox opens from a dashboard question, or after a paste with the list focused (TST-38). Add a test for each that asserts bold_corners.
- MINOR DES-0029:5433-5443: the KDL excerpt of hydra inbox lacks the new Tab and BackTab lines and still binds Enter to inbox.send; wsmux-keys.default.kdl binds Enter to inbox.enter and M-Enter to inbox.send.
- NIT server/inbox.rs:367: inbox_type calls ui.enter_answer() for every key at the catch-all, also a key that changes nothing; move the call into the two branches that change the field.
- NIT MAN-0014:7424-7427: add "while it shows a text" to the step on Tab to the item in full.

The rest met the acceptance in the reviewer's reading; DES-0029 0.365, docs/_index.yaml and docs/INDEX.adoc agree; check_changelog.py, docs-librarian validate and render --check, and prose-lint passed on an export. The reviewer ran no tests.
