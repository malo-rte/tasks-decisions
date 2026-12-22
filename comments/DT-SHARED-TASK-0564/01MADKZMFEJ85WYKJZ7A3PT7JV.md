+++
by = "dt-office"
at = 2026-12-22T00:56:20Z
+++

Automatic review of DT-SHARED-TASK-0564 (commits a1bf8e9 and 0c5b072), by code-reviewer and document-reviewer.

MAJOR (blocks approval):
- lib/system/dt-wayland/src/control/copy.rs:168-179: write_all polls for POLLOUT and then writes all that is left in one rustix::io::write on the requesting client's pipe, which is not set to O_NONBLOCK (reader.rs:132 makes it with PipeFlags::CLOEXEC only, and a pipe of another client can be blocking too). When the content is larger than the free space in the pipe and the reader stops reading without closing its end, the write blocks, the deadline `until` is never checked again, and the dt-wayland-send thread keeps the Zeroizing content in memory after Copied::withdraw or drop. This breaks the guarantee of Copied::offer that a client that reads no more before the deadline gets no more, and leaves a secret resident. send_to starts one such thread per request with no limit. Remedy: set O_NONBLOCK on `to` before the loop (rustix::fs::fcntl_setfl) and keep EAGAIN as poll again. Add a component test where the client asks for more than 64 KiB, reads one chunk and stops, the FakeClock passes the deadline, and the test checks that the send thread has ended (TST-35, TST-38).

MINOR:
- copy.rs, Serving: the copy's own data device receives a selection and a data_offer at each change of either selection; Serving never drains session.events.selections and never destroys those offers, so the queue and the compositor's offers grow while the copy lives. Drain them in until_withdrawn and destroy each offer.
- reader.rs:140,202,237: each Reader counts serials from 0 and an Offer does not record its reader, so an old Offer used on a new Reader can read the new content, a secret of a type the caller never saw. Use a process-wide AtomicU64 or a reader ID in Offer, and test Stale across readers.
- reader.rs receive with session.rs flush: flush returns Ok on WouldBlock and Incoming::next_chunk never flushes, so a receive request left in a full socket buffer is never sent and ends in TimedOut. Flush until sent, or flush in next_chunk before each poll.
- tests/component_data_control_sway.rs:47-49: without sway a test prints to stderr and returns, and counts as passed (TST-32). Report a skip that the run report records, or mark the tests ignored with a reason.
- lib/base/dt-wake/src/lib.rs:12-18: the crate doc lists three users (dt-spawn, dt-wire, treemenu-ui); README.md:9-12 lists the five that depend on it. Keep one list.
- copy.rs Copied::withdraw: the Errors section lists only Disconnected; the serving thread can also end with ControlError::Pipe. Document it and that the copy has ended then.

NIT:
- After Cancelled, destroy the source then, as the protocol asks.
- is_current stays true after the serving thread ended on a disconnect or pipe error; state that.
- lib/base/dt-wake/README.md:39-58: the example uses rustdoc hidden-line syntax that renders literally and is not compiled.
- lib/system/dt-wayland/Cargo.toml:6: shorten the description.

Not run: cargo and sway are not installed in the reviewers' container, so no build, test or clippy run was observed.
Reviewed up to: 0c5b072dd327cdc2642c041a1c88ee6a019baf15
