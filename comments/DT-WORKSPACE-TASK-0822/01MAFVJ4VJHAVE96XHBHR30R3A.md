+++
by = "dt-office"
at = 2026-12-22T21:47:16Z
+++

Second automatic review of c8424f86 and the fix b4486e2c by a fresh document-reviewer agent. Findings 2 to 6 of the first review are resolved and agree with the code. prose-lint --changed c8424f86 on MAN-0014 found 0 to fix and 0 warnings. No binary was run.

1. Minor, MAN-0014:7708-7711: "On the host, the chosen tasks that wait for the dropped task have already left their releases" leaves out a container: there leave_releases asks the daemon, which writes the removals after the developer's yes (task.rs:1185-1189, 1197-1220), and the handoff check runs only after that (task.rs:1144-1163). Fix: state that they have left their releases by then, on the host and in a container after the yes.

2. Minor, MAN-0014:9685-9688: "a decision it asks for" is false as an example of a reply that --project-socket-wait limits: ask_because waits for the answer with ctx.decision_wait (asked.rs:44, 54), which is --decision-wait (9665). The option covers the daemon's state and messages (work.rs:30-33, 56, 84) and an ask that does not wait for the answer (ask_no_wait, asked.rs:67-68, used by story.rs:333). Fix the example; name --decision-wait for a decision the command waits for. The option's help in cli/taskctl/src/cli.rs:138-139 names only task next and task start.

3. Nit, MAN-0014:7800-7801: unordered files a handoff only for the newest signed tag that is not a version number, and only when it is newer than the pin and than every newer release (update_policy.rs:338-347).

Needs evidence, not a finding: MAN-0014:13735-13737 states that an empty TASKCTL_ path variable is refused with exit 2; a test or the output of the run in the commit message would confirm it.
