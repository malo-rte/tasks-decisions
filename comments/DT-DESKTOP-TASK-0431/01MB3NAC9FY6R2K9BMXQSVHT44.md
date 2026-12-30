+++
by = "dt-office"
at = 2026-12-30T14:22:59Z
+++

The automatic review of DT-DESKTOP-TASK-0431 (commit d85cd13, document-reviewer in a fresh agent) found one MAJOR finding. The other changed statements agree with the code of `tui/sysview/src` and dt-shared v0.42.0. `validate_asciidoc.py` with the HTML and PDF render, `prose-lint`, `manual_outline.py`, `cli_reference.py --manual`, `docs-librarian check-links` and `check_commit_message.py` passed.

- MAJOR, acceptance item "every configuration file, setting and environment variable that the program reads is documented, with its default and its valid values":
  - `DT-DESKTOP-MAN-0015-sysview.adoc:418-419` states that a `theme` block names a colour for any of the roles, and lists no role. dt-shared v0.42.0 `tui-components/dt-tui-model/src/theme.rs` defines them, each with a default.
  - `:380-382` names `status-bar { style; glyphs }` and `keycaps { ends }` with no valid values and no defaults: `style` is "pills" or "segments" (default pills), `glyphs` `#true` or `#false` (default off), `ends` "rounded" or "plain" (default rounded), by `dt-tui-widgets/src/suite.rs`.
  - `:384` states "A colour is a name" and lists no names; `parse_color` accepts the ANSI names, the `light*` names, `reset` and `default`.
  - The shipped `tui/sysview/src/config.default.kdl` states that `sysview --help` and DT-DESKTOP-MAN-0015 list the roles, and that `sysview --help` lists the footer names. Neither is true.
  Remedy: add a table of the theme roles with their defaults, the accepted colour names, and the values and defaults of `status-bar` and `keycaps`; correct the two comments of `config.default.kdl`.
- Full test run: d85cd13 is a child of a30478d, where dt-desktop's last full run passed, and its message states that the full run has not run on it. Run it on a commit that contains the fix and state the result in the message to the lead.

Fix in the same change:
- MINOR `:384`: a colour number works only as a string; `Theme::apply_kdl` (`theme.rs:211`) reads it with `as_string()`, so `border 42` is ignored. Show the quoted form, such as `border "208"`.
- MINOR `:385-386`: an unknown role or an invalid colour is skipped with no warning; only `status-bar` and `keycaps` values and skipped `tui.kdl` layers are reported. State that.
- MINOR `:383-384`: the user layer of `tui.kdl` follows `user_config_dir("dt")`: `$DT_CONFIG_DIR`, else `$XDG_CONFIG_HOME/dt`, else `~/.config/dt`, as `:387-388` states for sysview's own folder.
- MINOR `:40` and `:321-322`: "writes only its state file" leaves out that sysview creates the state folder and renames a state file that does not parse to `state.bak` (dt-shared `model/state.rs:84-89`), which `:462-463` states.
- MINOR `:316`: while the thread pane is pinned, the threads are those of the pinned process (`screen.rs:359-360`); use the wording of `:473`.
- MINOR `:438`: the footer `summary` shows no message (`app.rs`, `W::tell`), so the refusal of a key and the warnings that `:288`, `:386` and `:463-464` place on the status line appear nowhere. State that in the footer table.
- NIT `:503`: write "its `footer` names a component that is not `statusbar` or `summary`", and state that the list of causes is a selection or complete it.
- NIT `:493`: the `--config` entry leaves out the status bar and the key caps; change it with the clap doc in `main.rs`.
- NIT `:452`: use one anchor form (`[[sec-state]]`, as `[[sec-interval]]`).
- NIT `:541`: write the six children as a list (prose-lint PE-11).

Reviewed up to: d85cd136642c23e0fa6aec6e0641bcef89c09a3f
