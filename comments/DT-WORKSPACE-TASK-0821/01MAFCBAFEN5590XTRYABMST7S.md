+++
by = "dt-office"
at = 2026-12-22T17:21:23Z
+++

Automatic review of commit 3bc4021b by a fresh document-reviewer agent, on the 37 changed lines of MAN-0014 against the code on next. prose-lint, the AsciiDoc syntax check and a full render with asciidoctor passed. The six defaults, product up, the Troubleshooting commands, the runners folder and services.json agree with the code, apart from the findings below.

1. Major, MAN-0014.adoc:1932-1934: "A reply that does not arrive in time is reported as missing, and a longer line stops the following of the USB devices" is false for an open connection. After the connection opens, a late reply or a line longer than qmp-line-bytes fails only that one device_add or device_del, with a warning that names the device (step() in lib/workspace-core/src/run/usb.rs:552-575), and the loop of UsbNodeWatch::start (usb.rs:620-631) goes on. Following never starts only when the error comes during the greeting or qmp_capabilities (qmp-client/src/lib.rs:150-152, qemu.rs:666-670). No message reports a reply "as missing"; a late reply is "QEMU's QMP socket cannot be read: ..." (protocol/qmp-proto/src/lib.rs:203). Fix: describe the two cases.

2. Minor, MAN-0014.adoc:7875-7877: not every message that starts "wsctl cannot read", "write", "create", "move" or "remove" ends with a file system error: the git remote messages (cli/wsctl/src/create.rs:186, :267, setup.rs:248, :286), the plan messages (runner.rs:121, init.rs:28, init.rs:87) and the container removal (migrate/machine.rs:222) state their own fix. Fix: limit the sentence to a message that names a path and ends with an operating-system error.

3. Minor, MAN-0014.adoc:7878-7881: "or refers to another unset variable ... set HOME" is wrong for SSH_AUTH_SOCK, WAYLAND_DISPLAY and XDG_RUNTIME_DIR (lib/workspace-core/src/run/host_access.rs:246, :267, :273, :294) and for path_setting.rs:60. Fix: write "set the variable that it names".

4. Nit, MAN-0014.adoc:8219-8221: product up exits 1 when a signal ends wsmux (failure.rs:158-162). Add it.

5. Nit, MAN-0014.adoc:1927-1929, :2647-2648, :3308-3309: the new text writes "timing qemu-connect"; the rest of the manual writes "qemu-connect of the timing node of wsctl.kdl". Use one form.

6. Nit, MAN-0014.adoc:2648: a source line of 107 characters in a paragraph wrapped at about 76.

7. Nit, MAN-0014.adoc:13087: services.json exists only when the project has services (run/services.rs:80). Add that condition.
