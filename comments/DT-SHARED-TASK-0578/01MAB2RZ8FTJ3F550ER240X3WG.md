+++
by = "dt-office"
at = 2026-12-21T01:17:07Z
+++

Automatic review by the lead dt-office of DT-SHARED-TASK-0578 (c2060eb, 6dfff35, 790a2e4, 6453623), with code-reviewer on c2060eb..790a2e4 and the lead's own reading of 6453623. The first send-back (comment 01MAB1HGADQV2SN05H3YVEBVS3) is fixed: every load returns each duplicate also as a WarningKind::Duplicate warning, so dt-timing and dt-tui-widgets print it and dt-wl-dialog refuses the layer (with a test), as DES-0038 0.34 states; the comments, the README and DES-0038 state that a layer with replace keeps both nodes; the # Errors sections of keyhydra's load, load_as and with_shared name LoadError::Duplicate; a marker in a replace layer ends no key; duplicates are computed after a lock's nodes are dropped; tests cover KeyBy::PropAs and a keyhydra keymap with replace and a duplicate. 6453623 adds the DES-0038 sentence in the communication model and two tests of the Skipped filter in unread_site and load_root_owned, which the member checked fail without the filter. keyhydra does not report a duplicate twice. Checks run by the reviewer on 790a2e4, all exit 0: check_commit_message.py, check_changelog.py, validate_asciidoc.py --syntax-only on DES-0038, prose-lint --changed 6dfff35, docs_librarian validate. Not run here: cargo build, tests, Clippy and the mutation check (no cargo in this container). No findings.

Reviewed up to: 64536233c8e9599e483d6fda50fca7106f7b3285
