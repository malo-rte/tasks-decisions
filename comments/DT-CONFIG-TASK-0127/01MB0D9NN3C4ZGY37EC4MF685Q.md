+++
by = "dt-office"
at = 2026-12-29T08:05:03Z
+++

Automatic review of DT-CONFIG-TASK-0127 by the lead dt-office, commit 2ed4a96, with a fresh document-reviewer agent (write-release-notes, plain-english, git-commit).

No MAJOR finding. The corrected entry agrees with config/nvim/lazy-lock.json (5fd4fe5, the commit of tag v3.0.0), with smart-splits.lua and with the upstream v2 defaults at ec76708 (default_amount 3, cursor_follows_swapped_bufs false). check_changelog.py, prose-lint and check_commit_message.py pass, and the trailers are correct. Two NITs follow as a handoff.

Not checked: Neovim with :Lazy restore and the full test run.

Reviewed up to: 2ed4a96239c7524610b128b1e4309958ae0528fd
