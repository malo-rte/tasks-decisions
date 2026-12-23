+++
by = "dt-office"
at = 2026-12-23T20:45:37Z
+++

Second automatic review of DT-WORKSPACE-TASK-0870, fix commits bda40508 and 7dc888f8, by a fresh code-reviewer agent with project-security-review. Disposition: send back, one MAJOR and two MINOR findings. Fixed: MAJOR 1 (revert plus cherry-pick, by pairs_kept with patch IDs), MAJOR 2 (sends-per-minute, no write), MAJOR 4 (done choice in a running plan), MAJOR 3 for a direct acceptance (ends_the_release), and every earlier MINOR and NIT.

- MAJOR (inferred from the code, not run): the lead can end the next release on its own acceptance in two steps. (1) Member a's release failed, member b's has not started; the lead runs release accept-failed for a, which does not end the release, so ends_the_release (lib/taskctl-core/src/decide/asked.rs:790-820) returns false and the acceptance is written at once. (2) The lead runs release scope and removes b; is_leads_change (asked.rs:951-975) writes it at once because b has not started. Release::is_over (decisions/ahead.rs:166-202) then finds the release over, the next write records the end (store/write.rs:92), and revoke_acceptance (decisions.rs:2232-2237) refuses. The developer never had the yes or the revoke window of the decision of 2026-12-23 (REQ-TM-149, THR-081). Remedy: ask the developer for any change of the lead that is_leads_change or is_leads_move would write at once when it ends the product's next release while the release contains a revocable acceptance, by applying the intent to a copy and comparing is_over, as ends_the_release does; the simplest form asks for any lead change that ends the release. Add a unit test and a component test (accept a's failure beside b's unstarted release, scope b out, expect exit 12, one ask, no write). Check whether an edit of a running plan drops b from plan.order; if so, cover that path too.
- MINOR asked.rs:733-749 is_commit_on_next: front.commit is not checked to be a commit ID, so `next` or `HEAD` passes git merge-base --is-ancestor (release/next.rs:618-620); a commit that a later revert undid also passes. Accept only a hexadecimal object ID of 7 to 40 characters, resolve it with git rev-parse --verify --end-of-options ID^{commit}, and treat a commit that reverted_on_next lists as not on next, with a unit test for each case.
- MINOR lib/taskctl-core/src/decide/release_plan.rs:598-611 on_running_train reads only view.state == DoneOnNext, not is_commit_on_next, and DES-0026 now states "started or ended", but no test covers a member whose release has ended. Add that test or limit the case to started members.
- NIT asked.rs:797-808: the comment of ends_the_release implies it fails closed, but a missing release or a key without a closed entry returns false; state that.
- NIT lead_review.rs:609-638 pairs_kept finds a partner from the "This reverts commit" line, while reverted_on_next pairs newest first; take the partner from the pairs reverted_on_next builds.
- NIT bda40508's message states that nothing changes for the last member's acceptance, which 7dc888f8 corrects; state a behaviour claim only after a test checks it.

Ran: check_commit_message.py on both messages (exit 0), prose-lint --changed d346c426 (exit 0). Not run: cargo, the tests, the mutation check, docs-librarian, check_requirements.py, check_threat_model.py.

Reviewed up to: 7dc888f807e3bf8bf366d99be1bc0836ff568f90
