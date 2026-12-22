+++
by = "dt-office"
at = 2026-12-22T19:30:33Z
+++

Automatic review of commit c8424f86 by a fresh document-reviewer agent, against the code of cli/taskctl and lib/taskctl-core on next. The hidden global options, the handoff, dep, task, release and review commands, the exit codes 3, 4 and 10, taskctl.kdl and the troubleshooting messages that the commit changes agree with the code. prose-lint --changed c8424f86^ (one optional PE-11 warning at 9655) and validate_asciidoc.py --syntax-only passed. No taskctl binary was run.

1. Minor, MAN-0014.adoc:7707-7709: "The drop runs the handoff's check first; when the check fails, nothing is dropped" is false when chosen tasks wait for the dropped task: drop_task in cli/taskctl/src/task.rs:1136 runs leave_releases, which writes the removal of the waiting tasks from their releases, before handoff::done_by_decision runs the check (handoff.rs:910-958; DT-WORKSPACE-TASK-0911). Fix: state that the task and its handoffs stay unchanged and that the waiting chosen tasks have already left their releases, until 0911 is done.

2. Minor, MAN-0014.adoc:7797-7799: the commit dropped "a signed tag that is not a version number" from the releases that get an upgrade handoff; unordered in lib/taskctl-core/src/deps/update_policy.rs:325-355 still files one, with the reason "its tag is not a version". Restore the case.

3. Minor, MAN-0014.adoc:9642 against 13823: the TASKCTL_TASKS_ROOT row now ends with the default $XDG_DATA_HOME/workspace/tasks (context.rs default_tasks_root 689-712), while the --tasks-root entry still ends at "else WS_TASKS_ROOT". Add the last default there.

4. Nit, 9754-9756: the second line of handoff reject is printed only when an open task had the handoff (handoff.rs:1026). State the condition.

5. Nit, 7995: wsctl tasks-root init without a directory creates the root of WS_TASKS_ROOT (cli/wsctl/src/cli.rs:1858-1862). Write wsctl tasks-root init <dir>, and name TASKCTL_TASKS_ROOT among the places to correct.

6. Nit, 7996: two spaces after "(exit 1)::".

7. Nit, 9682-9684: --project-socket-wait limits every reply on the project's socket (work.rs:49-56, asked.rs:67-68), not only that of task next and task start.

Needs evidence, not a finding: the sentence at 13728-13730 that a TASKCTL_ variable that sets a path counts as given depends on how clap treats an empty value.
