+++
by = "dt-office"
at = 2026-12-22T09:00:57Z
+++

Automatic review of DT-ARKIV-TASK-0212 (commit efceb11), by a fresh code-reviewer and a fresh document-reviewer on a clone of dt-arkiv's next. Reviewed up to: efceb11.

The code is sound: the engine of dt_backup_exclude::scope matches the removed blist module line for line except the new exclusion layer; no caller of backup_core::blist is left; the acceptance tests exist and fail without the rules; an unreadable folder, file or line is a warning. No exclusion file of dt-arkiv's own is needed, since it keeps no cache outside its catalog. The findings are in the documents and in one case of relative roots.

MAJOR:
1. DEV-TOOLS-ARCH-0016 (lines 89, 95, 101, 120, 123, 207, 274, 306-307, 315, 325, 334, 349, 371-372): the document still names backup_core::blist as blist's library, as the wrapper of the `ignore` crate and as wfm-execd's engine. Point it to dt_backup_exclude::scope of dt-shared (DT-SHARED-DES-0042, IF-BX-03), add the exclusion layer that decides first to the precedence, and raise the version.
2. DEV-TOOLS-ARCH-0017:271-273: "a thin wrapper over the same backup_core::blist" is false now; the one engine is dt_backup_exclude::scope through backup_core::job_walk.
3. DEV-TOOLS-REQ-0007:204-210: no requirement covers that blist and bbackup leave out the paths of backup-exclude.d, that these rules decide first and no `!` rule includes such a path again, and that an invalid line warns and does not stop the run. REQ-BLIST-012 states a precedence that no longer holds. Add a requirement with its verification row and amend REQ-BLIST-012.

MINOR:
4. cli/blist/src/main.rs:144-147 and 198: blist passes its roots to scope::walk as given, and a relative path matches no rule (DT-SHARED-DES-0042 line 291), so `blist .` or a relative `roots` entry lists every cached path without a warning. Make each root absolute against the current directory before the walk, with a test of a relative root.
5. DEV-TOOLS-DES-0003:64-67, 75-77: the introduction and the scope still claim the rule model, the .backupignore format, the pattern syntax and the precedence, which now belong to DT-SHARED-DES-0042. Move them to "Out of scope" with the link.
6. DES-0003:119-136, 365-370: the walk steps and the UTF-8 rule describe dt_backup_exclude::scope::walk and leave out the exclusion rules. Keep blist's own steps and refer to IF-BX-03 for the rest.
7. MAN-0006:119, MAN-0007:327, changelog.d/DT-ARKIV-TASK-0212.md:3: the folder is given as ~/.config/dt/backup-exclude.d/, while IF-BX-01 reads $DT_CONFIG_DIR, else $XDG_CONFIG_HOME/dt, else $HOME/.config/dt, and the system folders of $XDG_CONFIG_DIRS. State the order.
8. MAN-0006:126: state that only files named NAME.conf are read, and that files starting with `.` and backup files such as `x.conf~` are skipped.
9. MAN-0007:341-342: the snapshot limit is stated, but not its effect (the caches go into the archive) or what the user does about it until DT-ARKIV-TASK-0283 (a .backupignore or the job's ignore-global).
10. MAN-0006:6, MAN-0007:6, docs/_index.yaml:227, 241: set :doc-date: to the date of the change.

NIT:
- MAN-0006, the section on --strip-prefix: state that a root under a snapshot mount is not matched by the rules of backup-exclude.d.
- cli/blist/src/main.rs:213 and cli/bbackup/src/main.rs:79 both read the exclusion files, so a problem may be printed twice in a bbackup run; check that Borg's stderr keeps blist's copy, as the commit message states.

The later commits b17f929 and 13182ae change both manuals after efceb11 and were not reviewed; check points 7 to 10 against them.
