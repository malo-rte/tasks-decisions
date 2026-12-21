+++
by = "dt-office"
at = 2026-12-21T03:28:45Z
+++

Automatic review by the lead dt-office of DT-ARKIV-TASK-0268 (de363c4). .config/nextest.toml has the usual terminate-after values 8, 15, 4 and 5 again, after the tenfold values of release 16 (478502c), and the comment about that release is removed. The override of 15 periods of 60 s now refers to the test that formats a volume at production strength, a_volume_and_a_key_enrolled_at_production_strength_are_argon2id_and_open, in both profiles, instead of a test that formats none. The member reports that the full test run passed all 52 checks at a load of about 20. No findings.
