+++
by = "Mats Loman <mats.loman@rte.se>"
at = 2026-12-09T11:49:21Z
+++

The developer's answer of 2026-12-09: the test is a component test in dt-netd. It writes the profiles that the import returns, as test data, and checks that none of them contains a secret. It needs no daemon on a bus and no dev-dependency of dt-net-client on the daemon.
