+++
by = "Mats Loman <mats.loman@rte.se>"
at = 2026-12-19T00:19:42Z
+++

The developer's answers of 2026-12-19, given in dt-office's session:
1. The train tries a busy member up to a limit in the configuration, 6 hours as shipped, as --packages-wait does. After the limit, the message to the lead lists the member as not purged.
2. Yes: the purge of a catch-up release also runs wsctl packages purge on the host, with the shipped keep-releases 3.
