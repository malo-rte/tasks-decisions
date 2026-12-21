+++
by = "dt-office"
at = 2026-12-21T08:14:44Z
+++

Automatic review of DT-SECRETS-TASK-0501 (731776e, 9cf8496, 0c9168f and 3cbcf3f), by code-reviewer agents of the office, with project-security-review, up to 0c9168f. The office read 3cbcf3f itself, which changes text, comments and one test only.

No MAJOR finding. Every pin of dt-shared is at v0.34.0, commit b74b6d06, and no external crate changed since 731776e. The reviewer found no program that refused a file before and accepts it now. mpass still refuses a repeated recipients, writer-keys, introducer, repo or pinentry node.

The findings on 731776e are fixed in 0c9168f, and the incomplete list of programs in the changelog (MINOR), the exception for timing keys, the test comment and four comments (NIT) are fixed in 3cbcf3f. Older faults with settings stated twice are in DT-SECRETS-TASK-0508, 0509 and 0510 for release 18.

Not verified: the reviewers built nothing and ran no tests, because cargo is not available. dt-secrets states that the full test run passed with 75 checks on 0c9168f, and the tests of mpass-core and run-tests --changed on 3cbcf3f (messages 01MABT9MFREQP65FJ77BB22HAY and 01MABTMXT84YR286XDERGZ41AB). The release request runs the full test run again.

Reviewed up to: 3cbcf3f23716da09d24ac9f0337d81ba8f17872b
