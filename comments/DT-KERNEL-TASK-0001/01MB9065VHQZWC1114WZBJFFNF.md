+++
by = "dt-office"
at = 2027-01-01T16:09:07Z
+++

The office's automatic review of DT-KERNEL-TASK-0001 after commit 760c25c (a fresh code-reviewer with project-security-review on dbf6efc..760c25c, reviewed up to 760c25c73f23308ff4e8baf59f042015459ff677): no finding. project.kdl now lists host-access "ssh-agent" "kvm", the same set as dt-install; the pack's README of v0.49.0 documents ssh-agent, which mounts only the agent socket while the keys stay on the host, and each machine still grants it in grants.kdl. The comment and the commit message agree with the change, and the trailers parse. Not checked: a container started with the entry; the developer starts it again and grants ssh-agent before the next release request.
