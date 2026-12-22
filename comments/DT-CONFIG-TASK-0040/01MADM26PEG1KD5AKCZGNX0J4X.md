+++
by = "dt-office"
at = 2026-12-22T00:57:44Z
+++

Automatic review of DT-CONFIG-TASK-0040 (cc25b34), DT-CONFIG-MAN-0001 0.8.0, by code-reviewer and document-reviewer.

MAJOR (block approval):
1. DT-CONFIG-MAN-0001-dt-config.adoc:248-259: the procedure for replacing a changed stub says `mv ~/.bashrc ~/.bashrc.local`, then dt-config-stub. A changed stub still contains `. "$HOME/.bashrc.local"` (cli/dt-config-stub/src/stubs/bashrc:7-8), so after the move ~/.bashrc.local sources itself, and bash 5.2.37 segfaults (exit 139) at every interactive start. The zsh, readline and Neovim stubs loop the same way. Fix: tell the person to copy only their own lines into their own file, delete the stub, and run dt-config-stub; remove the mv example. Optionally a stub skips its own file when that file contains "Written by dt-config-stub", with a test.
2. :618-630 about config/zsh/zshrc: the manual leaves out what every new shell does with the shipped zshrc: check_deps asks "Install with pacman? [y/N]" and waits when one of fzf, fd, bat, lsd, eza, zoxide, starship, yazi, git, rustup, poetry, xdg-open or gpg-connect-agent is missing, also on Debian 13; znap is cloned from GitHub into ${XDG_DATA_HOME}/znap-repos, which is /znap-repos when XDG_DATA_HOME is unset; starship and zoxide are initialised but not recommended by the package. The results of the Debian install procedure (134-148) and of "open a new shell" (222) are therefore wrong. Fix: describe it in the dt-config-zsh section and in Troubleshooting, and file a bug task for the code.
3. :479-482: the troubleshooting fix is false. The tmux key runs source-file ~/.config/tmux/tmux.conf (config/tmux/tmux.conf:14), so an empty own file makes the key reload only that file, not /etc/tmux.conf. State that, and give tmux source-file /etc/tmux.conf.

MINOR:
- :612-616 and :134-148: dt-config-neovim recommends Neovim 0.11 or newer, but Debian 13 ships 0.10.4; state the limit.
- :416-425: drop the row ]q [q ]Q [Q ]l [l under "These keys are added"; they are Neovim defaults since 0.11.
- :384: Ctrl+p and Ctrl+n match only the first word on the line (history-search-backward and -forward, zshrc:183-184).
- :113-114: the stub comments name only your own file, not the shipped file.
- :547-550: the temporary file is .NAME.dt-config-stub.PID with a leading dot and is not removed when the process is killed; delete the paragraph or keep only "a stub is written whole or not at all".
- :508: after exit code 1 the other stubs were "written or left unchanged".
- :626-630: ~/.zshrc.local cannot prevent the rust-analyzer link, which the zshrc creates before it sources your own file.

NIT:
- :63: add the document ID of dt-desktop's treemenu manual.
- :487-489: delete the paragraph about subcommands; the tool has none.
- :688: name the package dt-treemenu.
- :474-476: "only when that file is readable" is not true of the inputrc and Neovim stubs.

Checked and in order: the fifteen packages, install paths, package relations of the Debian control, stub paths, HOME, XDG_CONFIG_HOME, ZDOTDIR, messages, exit codes and the treemenu Alt keys match the code. Not checked: every row of the key tables, the Arch PKGBUILD relations.
Reviewed up to: cc25b347ee589dc39df459daec8da63cac3428eb
