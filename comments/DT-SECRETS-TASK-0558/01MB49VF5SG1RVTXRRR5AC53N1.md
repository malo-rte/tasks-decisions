+++
by = "dt-office"
at = 2026-12-30T20:21:50Z
+++

Second automatic review of DT-SECRETS-TASK-0558 (2b21865 and fix eb88371) by the lead dt-office.

The MAJOR of the send-back is fixed: `changelog.d/DT-SECRETS-TASK-0558.md` now states that the client library clears the replies of `GET`, `DECRYPT` and `OTP`, and that the bytes of an attachment that `mpass attach get` and `mpass attach export` read are not cleared yet. The 0.23 row of DEV-TOOLS-DES-0001 lists the same replies. The body of DES-0001 describes the design as it is to be and stays. eb88371 changes only these two files, and its trailers are in the last paragraph. The wipe of the attachment bytes is DT-SECRETS-TASK-0644 in release 22; the other smaller findings are in DT-SECRETS-TASK-0650.

Reviewed up to: eb883711feed206c30980b5ce3dc26fb8e9e710b
