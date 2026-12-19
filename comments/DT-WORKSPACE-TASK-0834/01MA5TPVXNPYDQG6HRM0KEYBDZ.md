+++
by = "Mats Loman <mats.loman@rte.se>"
at = 2026-12-19T00:19:58Z
+++

The developer's answers of 2026-12-19, given in dt-office's session:
1. Yes: the runner request states the client's largest chunk, as BLOCK n of dt_wire::blocks does. The runner sends chunks of the smaller of the two sizes, with runner-chunk-bytes and runner-request-bytes in wsctl.kdl. The change to the runner protocol is accepted.
2. limits { key-bytes } in wsmux.kdl stays, as the buffer of one key frame.
3. limits { pane-input-bytes } is a size refusal, and it goes. wsmux feeds a large paste into the session in chunks as the input queue drains, and the setting becomes the size of one chunk.
