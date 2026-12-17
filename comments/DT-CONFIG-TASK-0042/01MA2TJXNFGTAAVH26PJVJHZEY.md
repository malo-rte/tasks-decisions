+++
by = "Mats Loman <mats.loman@rte.se>"
at = 2026-12-17T20:20:05Z
+++

cat ~/.local/bin/tmux_kill_window.sh #!/bin/bash  idx="${1}"  window_count=$(tmux list-windows | wc -l)  if [ "$window_count" -eq 1 ]; then     tmux new-window     sleep 0.1     tmux kill-window -t "${idx}"     sleep 0.1     tmux move-window -r else     tmux kill-window -t "${idx}"     sleep 0.1     tmux move-window -r     sleep 0.1      if tmux list-windows -F '#{window_index}' | grep -q "^${idx}$" ; then         tmux select-window -t $idx     else         if [ "${idx}" -gt "1" ] ; then             tmux select-window -t $(expr "${idx}" - 1)         else             tmux select-window -t 1         fi     fi fi
