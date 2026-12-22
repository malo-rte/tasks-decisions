+++
by = "dt-office"
at = 2026-12-22T13:03:48Z
+++

Automatic review of DT-NET-TASK-0055 (commit 09bf769), by a fresh document-reviewer. The manual matches the code of dt-net-gui on everything it states; the packaging, the registration, prose-lint, validate_asciidoc.py and the docs-librarian checks pass. No finding is MAJOR. These remain:

MINOR:
1. gui/dt-net-gui/src/cli.rs:3 and DT-NET-MAN-0004:94: the about text that --help prints states that the program "lists, starts, stops and edits Wi-Fi and VPN connections", while the manual (lines 21-23) states that it does none of this, and line 94 sends the reader to that text. The same text is in cli/dt-net/src/cli.rs:3 and tui/dt-net-tui/src/cli.rs:3. The task asks for a separate task for a gap the manual cannot fix; file a code task that makes the about text of the three programs describe what ships.
2. DT-NET-MAN-0004:35-36: the manual is for a person who starts the program "from a launcher of the desktop", but the package installs no .desktop file, and from a launcher the program prints nothing anyone sees. Drop the launcher clause, as DT-NET-MAN-0002 does.
3. DT-NET-MAN-0004:135-145 (needs evidence): the table of variables lists NO_COLOR and CLICOLOR_FORCE only; clap 4.6.10 through anstyle-query 1.1.6 likely also reads CLICOLOR=0 and TERM=dumb. Confirm against the source or the built binary and add them to the four manuals.
4. Commit message of 09bf769 (also 633fff9 and 787a3da): check_commit_message.py fails with GC-12 at line 16, because Refs: and Claude-Session: are in separate paragraphs, so git does not read Refs: as a trailer. The commits are pushed; put all trailers in the last paragraph from now on.

NIT: DT-NET-MAN-0004:44-45 (and MAN-0001, 0002) name Debian and Arch Linux but not the Nix package; lines 112-114 keep the template sentence about one section per command and subcommands for a program without commands.

Not run: cargo builds and the real --help output (no Rust toolchain on the review machine), the package builds, the full test run.

Reviewed up to: 09bf769
