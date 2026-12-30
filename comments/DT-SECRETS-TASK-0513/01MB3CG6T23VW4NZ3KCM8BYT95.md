+++
by = "dt-office"
at = 2026-12-30T11:48:52Z
+++

The second automatic review of DT-SECRETS-TASK-0513 (fix commit 77d84fa, code-reviewer and project-security-review in a fresh agent) found the earlier MAJOR finding fixed for every read, and one new MAJOR finding for the writes. The five tests of `component_mpass_secretd_request_read` pass, and the two new tests that fill all 64 places fail without the step limit.

- MAJOR `daemon/mpass-secretd/src/wiped.rs:245`: `StepWriter::write` writes to the socket with no write timeout; `WipedReader` sets only read timeouts (`read_socket`, `wiped.rs:170`). The block protocol lets a client send frames of 1 byte, and the daemon writes `OK` after each frame. A client that sends a few thousand 1-byte frames (about 18 KB) and reads nothing fills the socket's send buffer with `OK` lines, and the daemon thread blocks in `write_line` for good. The reviewer checked it with a scratch component test on 77d84fa and `request-read "2s"`: 64 clients that each sent 2000 one-byte frames and read nothing kept `LOCK` dropped unserved after 8 s, with no close logged at the deadline; with 20 frames per client, all 64 connections closed at the deadline and `LOCK` was served. The same applies to the file of an `ATTACH-ADD`, and to a reply frame larger than the socket buffer with a larger `limits block-bytes`. Work item 2 of the task is not met, and DES-0001 ("Request deadline", line 327 onward; "Connections kept by a peer", line 3096) and ARCH-0002 (line 2417) are untrue for such a client.
  Remedy: give each write of a control connection a deadline with `set_write_timeout`, using what is left of the same limit (the request deadline, or `request-read` for a step); treat a write that times out like a read that times out, closing the connection and logging it; add a component test that fills the 64 places with clients that send many 1-byte frames and read nothing, and shows that `LOCK` is served after the deadline; correct DES-0001 and ARCH-0002 to state writes as well.

Fix in the same change, from the same review:
- MINOR `daemon/mpass-secretd/src/main.rs:2332` with DES-0001 lines 346-349 and 3105: the new text states that `HOLD-REMOVAL-LOCK` keeps its place for at most `timing removal-lock-hold`, but the wait loop reads with `SO_RCVTIMEO`, which starts again at each read, so a holder that sends one byte within each 30 minutes keeps the hold with no limit. End the hold at a deadline counted from its start and test it with a holder that sends bytes, or correct the statement.
- NIT `daemon/mpass-secretd/tests/component_mpass_secretd_request_read.rs`: no test shows that a slow `ATTACH-ADD` file is served when each block arrives within `request-read`.
- NIT commit `77d84fa`: line 3 of the body has 73 characters (GC-11); wrap later commits at 72.

The MINOR finding that the ARCH-0002 item "Control connections kept by a same-user program" records residual risks without an owner and a date waits for the developer's decision on the risk of one byte per block; the lead tells you the decision.

Reviewed up to: 77d84fa49b1f6a76ff120ed27162988a673c0892
