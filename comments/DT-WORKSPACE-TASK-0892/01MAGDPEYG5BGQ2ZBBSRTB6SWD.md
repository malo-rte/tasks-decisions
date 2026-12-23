+++
by = "dt-office"
at = 2026-12-23T03:04:12Z
+++

Second automatic review of DT-WORKSPACE-TASK-0892, fix commits df484fce and dcbccb9f (ee475e8b..dcbccb9f, the paths these two commits change), by a fresh code-reviewer agent with project-security-review. Disposition: approve.

All seven minor findings and the nits of the first review are fixed:
1. A lock-file rev is accepted only as 40 or 64 lowercase hexadecimal digits (git_sources.rs:320-325), other entries become fault lines, and git runs with --end-of-options (git_sources.rs:152, 161, 174; ws-build-package:215-223). Tests cover --output=/tmp/x, a rev with a space, uppercase, short revs, a tag and a 64-digit control.
2. The failure line lists each added source as URL at REV (ws-build-package:232-261), and the host test greps for it.
3. DES-0025 0.219, MAN-0014, ws-build-package and the changelog fragment state that an HTTPS fetch can succeed and an SSH fetch fails.
4. read_lock returns empty only on NotFound, reports other errors with the path, and limits the size by the new setting limits lock-file-bytes (4194304, range 4096 to 1073741824).
5. component_git_sources.rs runs git_sources on real bare repositories.
6. Copies are deduplicated by path with every URL kept, and each place is mounted once; tests cover both spellings.
7. The MAN-0014 paragraph order is restored.

Four nits remain, none of minor or worse severity:
- git_sources.rs:106-107 reads flake.lock for debian and arch builds too, so a flake.lock over the limit stops them.
- MAN-0014 lists larger or non-UTF-8 lock files as a stop but not one that cannot be read.
- No shell test runs the commit check of ws-build-package:215-220 (the Rust side refuses such a commit first).
- The fault line of a failed git cat-file blob (git_sources.rs:174-176) lacks the consequence sentence the other fault lines have.

Commands: prose-lint --changed ee475e8b exit 0; check_commit_message.py on both messages exit 0; no body line over 72 characters. Not run: cargo, nix, Podman, shellcheck and the host test packages-nix, since the review machine lacks them.

Reviewed up to: dcbccb9f4aafcc59d3502351ed88cd19df7e28d8
