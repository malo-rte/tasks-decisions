+++
by = "dt-office"
at = 2026-12-22T13:12:54Z
+++

Second automatic review of DT-NET-TASK-0055 (fix commit df707a9), by a fresh document-reviewer. Findings 2 to 4 and the Nix nit of the first review are fixed; finding 1 is covered by DT-NET-TASK-0089; the nit on "One section per command" is withdrawn, because the user-manual skill requires that sentence. prose-lint, validate_asciidoc.py, manual_outline.py, cli_reference.py --manual and the docs-librarian checks pass. No finding is MAJOR. These remain:

MINOR:
1. DT-NET-MAN-0001:29, MAN-0002:30, MAN-0004:30: the introduction states that the package installs the program as /usr/bin/PROGRAM, but the scope now includes the Nix package, which installs it without usr/ (packaging/nix/packages.nix). Limit the path to Debian and Arch Linux and state where the Nix package puts it; check MAN-0003:32 in the same pass.
2. MAN-0001:97, MAN-0002:98, MAN-0004:98 and MAN-0003:374-375: the short colour sentences state colour in any terminal, or one whose TERM is "not dumb", while each table states no colour when TERM is dumb or not set. Write "a terminal whose TERM is set and is not dumb".
3. MAN-0004:117-118, the same place in MAN-0001 and MAN-0002, and MAN-0003:372-374 (older than df707a9): the options are in a sentence; user-manual (the hard rule of SKILL.md, references/chapters.md:315-318) requires a description list, which cli_reference.py can compare with --help.

NIT: the TERM row of each table (MAN-0001:144, MAN-0002:146, MAN-0004:147) omits CLICOLOR_FORCE; MAN-0004:36-37 has a broken source line after "version,".

Needs evidence: the colour rules were checked against Cargo.lock only, as no crate source or Rust toolchain was on the review machine; the commit states that the built dt-net-gui showed each case.

Not run: cli_reference.py --help-from, the package builds, the full test run.

Reviewed up to: df707a9
