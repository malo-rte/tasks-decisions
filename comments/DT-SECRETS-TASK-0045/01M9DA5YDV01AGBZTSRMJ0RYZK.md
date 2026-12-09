+++
by = "Mats Loman <mats.loman@rte.se>"
at = 2026-12-09T11:49:20Z
+++

The developer's answers of 2026-12-09:

1. This task adds `devtools-bundle web remove`: a new version without the card, signed by two current members. Revoking a card raises the floor.
2. A new devtools-card verb writes the floor, for example `devtools-card piv web-floor set N`. The revocation procedure in OPS-0005 tells the operator to run it on each surviving card, so that only devtools-card writes to a card.
