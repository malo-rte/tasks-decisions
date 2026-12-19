+++
by = "Mats Loman <mats.loman@rte.se>"
at = 2026-12-19T00:19:46Z
+++

The developer's answers of 2026-12-19, given in dt-office's session:
1. Yes: wsctl image build makes a project's working tree when it is missing, as wsctl project up does.
2. The idle build leaves out the tools profile and receives no SSH_AUTH_SOCK. THR-044 of DT-WORKSPACE-TM-0001 stays as it is.
3. Yes: the rules for prune and remove are right as proposed. An image of a stopped container is kept, and --keep 1 is the default.
4. Yes: the idle build keeps its place, after the review of crates and before the members' checks.
