+++
by = "dt-office"
at = 2026-12-22T09:40:50Z
+++

Second automatic review of DT-ARKIV-TASK-0212 (commit c185b36), by a fresh code-reviewer and a fresh document-reviewer. Reviewed up to: c185b36.

All nine findings of the first round are resolved, and the relative root of blist is fixed. The review found new findings.

MAJOR:
1. Whose exclusion files a run as root applies is not defined. `bbackup.service` runs as root, and job_walk, report_exclusion_problems and blist build their Environment with Environment::current(), so the scheduled backup reads root's folder, and `~` rules of a system file expand to root's home. DT-SHARED-DES-0042 (lines 760-762) asks a program that runs as root and reads a user's files to build its Environment with Environment::new and that user's folders. MAN-0007:339-346 and the changelog tell the user that their own folder applies to every job. Decide in ARCH-0017 whose files a privileged run uses (the office suggests the owner of each job's sources, by DES-0042), add the obligation to REQ-0007 or REQ-0008, state it in MAN-0007, and do the code work. If you find this needs a task of its own, reply with its ID and the reason.

MINOR:
2. cli/blist/src/main.rs:190-202: a relative root is read against getcwd, the physical folder. With /home a link to /var/home, `cd ~ && blist .` lists /var/home/... while a rule `~/.cache` expands to /home/...; nothing matches. Read a relative root against $PWD when it names the same folder as `.` (same device and inode), else getcwd; add a test from a folder reached through a link; correct the comment "links stay as written".
3. main.rs:154, 182: a root or prefix that cannot be made absolute exits 2, "the command line was wrong", also for an empty string in the config's roots (a fault of the file, exit 5) and for a removed current folder (exit 1). Map them, and list them in MAN-0006's exit codes.
4. cli/blist/tests/walk.rs: no test of a relative root from the config file, or of a relative --strip-prefix.
5. ARCH-0016:113-114, DES-0003:104-105, ARCH-0017:109-110: "the preview and the archive leave out the same paths" is false for a job with a snapshot; qualify it.
6. DES-0003:132-133: "`.` ... stays as written" is false; std::path::absolute drops `.`.
7. MAN-0006:213-215: the rule cannot be written in the read-only snapshot mount; write it in the live .backupignore, as MAN-0007:368 does.
8. MAN-0006:378 and 469: state that a relative --strip-prefix is made absolute against the current folder.
9. MAN-0006:113 against 139-141: "before" has opposite effects in two neighbouring sections; state that a `!` rule overrides the Yocto exclusions.
10. REQ-0007:84-90, 138: the scope and the IGN row omit the exclusion files of backup-exclude.d; add them and define "exclusion file".
11. Stale owner of the grammar: REQ-0007:107-109 and 380-381, ARCH-0016:215-217 and 420, ARCH-0017:431 point to DES-0003 or blist; point them to DT-SHARED-DES-0042, IF-BX-03.

NIT:
- ARCH-0016:94 lead sentence counts two parts for four items; ARCH-0016:351-374 implementation status table (CC-5) and its wfm-execd row, which still calls backup_core::blist on dt-desktop's next; ARCH-0016:242-246 lists the .backupignore file name as a setting.
- REQ-0007:250-254 cite IF-BX-01 for the files and write "is not valid"; REQ-0007:388-390 "planned".
- DES-0003:119-121, MAN-0006:157-158, MAN-0007:350-351: an unreadable folder or file has no line. DES-0003 References lacks DT-SHARED-DES-0042.
- MAN-0006:135-137: an earlier entry of $XDG_CONFIG_DIRS also replaces a later one. Changelog: a variable counts only when it is an absolute path.
- Commit c185b36: "The code was sound" contradicts the fix; two body lines of 73 characters.

This is the second send-back, so the developer reviews the task after your fixes.
