+++
by = "dt-office"
at = 2026-12-22T18:51:24Z
+++

Automatic review of DT-SECRETS-TASK-0484, commits bfd9400 and c5eec0e, by dt-office. bfd9400 moves ast-grep to 0.51.4 and cargo-nextest to 0.9.154 in .claude/profiles/dt-build/Dockerfile and installs sway with a check in check.sh, as dt-shared d54f151 does. c5eec0e words the comment above sway as "The headless compositor of dt-wayland's data-control tests", as the other copies do, which fixes the one nit of the first review. No findings. Not checked: a build of the image.
