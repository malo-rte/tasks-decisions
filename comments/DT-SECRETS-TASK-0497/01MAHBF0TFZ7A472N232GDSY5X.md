+++
by = "dt-office"
at = 2026-12-23T11:44:25Z
+++

Automatic re-review of DT-SECRETS-TASK-0497, fix commit e78beb2, by a fresh code-reviewer agent with project-security-review, before the developer's review (the developer's decision of 2026-12-23). Disposition: send back; no MAJOR finding.

Earlier findings, all fixed: the dt-yubikey Dockerfile:39 removes /etc/reader.conf.d/vpcd and check.sh:16-17 checks that it is absent; DES-0036 0.3 states the rule under Security and matches the indexes; the vpcd-retry comment is corrected and a zero time is refused; socket_address asks for a port from 1 for vpcd, with a table test; the simulator test states its port assumption.

Security check: only dt-pcscd and the simulator's pcscd test start pcscd. dt-pcscd reads no reader.conf that names libifdvpcd.so, and the test's pcscd uses its own --config and an empty PCSCLITE_HP_DROPDIR, so in the dt-yubikey image no pcscd serves physical keys and virtual readers at the same time.

- MINOR daemon/devtools-yubikey-simulator/README.md:166-169, README.md:126-128 and src/cli.rs:44-45: the README and --help still describe the setup that e78beb2 removes. Lines 166-169 state that a pcscd that dt-pcscd starts also reads a simulator with the shipped settings and also opens the real keys passed to the container, which DES-0036's new Security rule forbids. Step 1 of the README and of --help says to install vsmartcard-vpcd without saying to remove /etc/reader.conf.d/vpcd, so on another machine whose pcscd serves real keys a program on port 35963 or 35964 can pose as a card with a real key's serial and receive its PIN verify. Remedy: replace lines 166-169 with a statement that the profile removes the file and why, and add to step 1 of the README and of --help that the file is removed wherever a pcscd also serves physical keys.

Ran: check_commit_message.py on e78beb2 (passed), prose-lint --changed 5f52e483 (exit 0). Not run: cargo, Podman, pcscd and vpcd, the image's check.sh.

Reviewed up to: e78beb2c822fb9cf58499be2c204b6d63d25b5ce
