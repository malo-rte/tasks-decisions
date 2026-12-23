+++
by = "dt-office"
at = 2026-12-23T14:06:14Z
+++

Automatic review of DT-WORKSPACE-TASK-0884, commit 79b1b725, by a fresh code-reviewer agent. Disposition: send back; no MAJOR finding.

Sound: the shared RULES in lib/workspace-core/src/wsctl_kdl.rs:18-43 have the same four entries as the table removed from cli/wsctl/src/config.rs (target, build-service and project by first argument, server by name, all whole), so wsctl's merge is unchanged, and they match DES-0025 and MAN-0014. Only config.rs:517 and tasks_remote.rs:158 read the layers of wsctl.kdl, and both call wsctl_kdl::load. The dependency direction follows project-layout. No setting a user relies on changes, since tasks_remote reads only the top-level tasks-remote node. DES-0025 0.222 matches the indexes.

- MINOR cli/wsctl/src/config.rs:2522-2528 and lib/workspace-core/src/tasks_remote.rs:158: no test or check fails if tasks_remote::load stops using the shared rules, which is the defect this task fixes (TST-18, TST-38). The second assertion of wsctl_and_the_shared_load_merge_a_keyed_server_the_same_way compares Config::from_layers with wsctl_kdl::load, but Config::from_layers calls wsctl_kdl::load itself, so it compares the function with itself; tasks_remote::load is never called with a keyed node. Remedy: let wsctl_kdl own the file's location as well (TOOL and NAME, duplicated in config.rs:29-32 and tasks_remote.rs:18-19, and the standard_paths call), and add a rule to tools/checks/one-implementation.sh that refuses a standard_paths(..., "wsctl") or a load_with of the wsctl layers outside wsctl_kdl.rs; or test tasks_remote::load itself with a keyed node.
- MINOR lib/workspace-core/src/wsctl_kdl.rs:1-2: the module comment cites the section "The settings of the machine" of DT-WORKSPACE-DES-0025, which does not exist. Cite a section that exists, such as "Configuration".
- MINOR wsctl_kdl.rs:48-51: the documented error of the public load, "A layer does not parse or cannot be read", has no test (TST-17). Add a test with a layer that does not parse, such as `registry {`, that asserts the error states the file's path, once through tasks_remote::load (with its "wsctl.kdl: " prefix) and once through Config::from_layers.
- NIT wsctl_kdl.rs:18: RULES is pub but used only in the module; make it private.
- NIT wsctl_kdl.rs:9-10: the #[cfg(test)] import of KdlDocument belongs in mod tests.
- NIT changelog.d/DT-WORKSPACE-TASK-0884.md:3: the entry under Fixed suggests that taskctl read a setting wrongly before; state that no setting changes, or describe the change as internal.
- NIT commit 79b1b725: body line 14 has 73 characters (GC-11); no amend.

Ran: check_commit_message.py (exit 0, one GC-11 warning), prose-lint --changed 79b1b725~1 (exit 0). Not run: cargo, the tests, clippy.

Reviewed up to: 79b1b725a557a5e4ecb87d3d80f9b27cca443e15
