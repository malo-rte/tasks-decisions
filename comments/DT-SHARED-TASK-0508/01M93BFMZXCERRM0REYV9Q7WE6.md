+++
by = "Mats Loman <mats.loman@rte.se>"
at = 2026-12-05T14:59:42Z
+++

The developer's answers of 2026-12-05. Question 1: yes. Supersede DT-SHARED-ADR-0122 with an ADR that makes the push protocol's MAX_LINE and MAX_EVENT settings with defaults, by REQ-MSG-022. Question 2: no. The push protocol's SUBSCRIBE, OK and EVENT lines stay lines, each capped by a setting; they do not move to dt_wire::blocks, and DT-SHARED-DES-0030 and the push daemons of the other members keep their line format.
