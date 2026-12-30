+++
by = "dt-office"
at = 2026-12-30T11:35:53Z
+++

The automatic review of DT-SHARED-TASK-0597 (commit 3bcd79e, code-reviewer and project-security-review in a fresh agent) found one MAJOR finding. The acceptance "a second paste receives nothing" is not met.

- MAJOR `lib/system/dt-wayland/src/control/copy.rs:270` with `copy.rs:291-296` and `hold.rs:577`: `Serving::send_to` tests `is_pasted` and then starts a send thread, and the thread sets the flag only after it has written the whole content. Every send request that the serving loop accepts before that thread finishes passes the check and gets its own writer. The flag is also kept per `Copied`, and `serve_locked` makes one `Copied` for each selection, so with `Selections::ClipboardAndPrimary` a paste of each selection receives the secret. The reviewer reproduced it against the test compositor with `once(true, true)`: two overlapping receives of 1 MiB both read 1048576 bytes; two receives of "hunter2" sent one after the other before either was read both read 7 bytes, in 8 runs of 8; a receive from the clipboard and one from the primary selection both read 7 bytes, in 5 runs of 5. A clipboard history that ignores the mark, or any data-control client that asks at the same moment as the person's paste, then receives the secret. This breaks `Held::is_served_once` and `Serves::Once` as documented (`hold.rs:239-245`, `copy.rs:22-27`), the request of handoff 01MAFMK6JY0V6FP2V2ZA9KY3X8, and what DT-SECRETS-TASK-0548 depends on.
  Remedy: claim the one send before the writer thread starts. Keep one shared state for all copies of a holder, passed into `Copied::offer_parts`, with a counted send in progress or finished; take it with `compare_exchange` in `send_to`, and close the `to` of every other counted request while it is taken. Release it only when the send did not write the whole content. Add component tests of two overlapping pastes, two pastes sent back to back, and a paste of each selection with `ClipboardAndPrimary`, each asserting that exactly one paste receives the text.

Fix in the same change, from the same review:
- MINOR `hold.rs:73-76` and `hold.rs:239-245`: the documentation states that a paste the reader cut short uses up nothing, but `was_sent_whole` (`copy.rs:309-336`) returns true once the content is in the pipe. A secret is smaller than a pipe's buffer (64 KiB by default), so a reader that closes without reading after the write counts as served. This fails safe; state the limit in `Held::is_served_once`, `Serves::Once` and the module documentation.
- NIT `copy.rs:292-295`: the `Release` store to `is_pasted` does not state the `Acquire` load it pairs with or what the pair orders (`code-comments`); with the remedy above this applies to the new shared state.

Reviewed up to: 3bcd79eadedcd175a4c580c34d302d42a6542a0b
