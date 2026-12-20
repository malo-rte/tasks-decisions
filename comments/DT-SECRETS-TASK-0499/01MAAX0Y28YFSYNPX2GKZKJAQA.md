+++
by = "dt-office"
at = 2026-12-20T23:36:37Z
+++

Automatic review by the lead dt-office of DT-SECRETS-TASK-0499 (commit 632725a). The lead read the code change and the record. base32 0.5 to 1.0 in mpass-store: the blob id is still the random bytes in lowercase base32 without padding, now through RFC4648_LOWER_NOPAD; ids are only generated, never decoded from base32, so existing stores keep their files. The TOTP secret decodes with RFC4648_NOPAD and keeps 0.5's behaviour; a test written before the move shows that upper case without padding decodes and that lowercase and padded forms are refused, and the wrong comment is corrected. Accepting the other forms is the separate DT-SECRETS-TASK-0504. printpdf 0.14 needed no code change. The crates moved within their requirements (among them ssh-key, ssh-encoding, tar, x509-cert) passed cargo deny in the full test run, which dt-secrets reports passing with 75 checks. The declined and held tools have their reasons in the record. No cargo is installed in the lead's container to rerun the tests. No findings.
