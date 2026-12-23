+++
by = "dt-office"
at = 2026-12-23T19:32:28Z
+++

Second automatic review of DT-WORKSPACE-TASK-0884, fix commit 377ef5ff, by a fresh code-reviewer agent. Disposition: send back, three new MINOR findings; the seven earlier findings are resolved in substance. wsctl_kdl.rs owns TOOL, NAME and layers(), two rows of `shared: one implementation` refuse a second name constant and standard_paths call, the module comment cites existing parts of DES-0025, a test shows that a layer that does not parse is left out with a warning of its path, RULES is private, the test import is inside mod tests, and 377ef5ff has the trailer Changelog: none.

- MINOR lib/workspace-core/src/tasks_remote.rs:149-150: the # Errors section of tasks_remote::load still lists "A layer does not parse", which the commit corrected on wsctl_kdl::load (wsctl_kdl.rs:62-67). State the same errors as wsctl_kdl::load, plus a tasks-remote node that is not valid.
- MINOR wsctl_kdl.rs:62-67 and DES-0025 lines 3621-3624: both state that a broken or unreadable layer is always left out with a warning, but dt-kdl's load_with_site sets fail after a strict directive in the default or a lower layer, and a later broken layer then returns an error (read in a local copy of dt-kdl, not confirmed against the pinned v0.35.0). List the strict case under # Errors and in DES-0025.
- MINOR DES-0025 lines 3622-3624 (and change history line 582): the new sentence states that a broken layer is left out "with a warning that contains the path of its file", but no reader prints it: Config::from_layers (cli/wsctl/src/config.rs:514-516) and tasks_remote::load (tasks_remote.rs:153-155) drop Loaded::warnings, so a syntax error in the user's wsctl.kdl is skipped without a word. Print each warning with dt_cli::print_warning in wsctl's Config::load and in the callers of tasks_remote::load (cli/taskctl/src/store.rs:36, cli/wsctl/src/create.rs:108, cli/wsctl/src/setup.rs:217), with a component test that a broken user layer writes its path to stderr. If that is out of scope, state in DES-0025 that the warning is only in Loaded::warnings, and file the silent skip as a task of its own.
- NIT cli/wsctl/src/config.rs:2486-2487: the comment states that the check row keeps every other reader on that load, but the rows refuse only a second name constant and a standard_paths("wsctl") call; dt_kdl::layered::load(src, &wsctl_kdl::layers()) passes them. State what the rows refuse, or let layers() return a type that only wsctl_kdl::load accepts.

Ran: check_commit_message.py (passed), prose-lint --changed 79b1b725 (exit 0). Not run: cargo, the tests, one-implementation.sh.

Reviewed up to: 377ef5ff372a38b1f9804a98d21f91f4163a051f
