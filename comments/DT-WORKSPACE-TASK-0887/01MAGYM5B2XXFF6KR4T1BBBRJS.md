+++
by = "dt-office"
at = 2026-12-23T08:00:02Z
+++

Second automatic review of DT-WORKSPACE-TASK-0887, commits 2a01893c and 82701ff1, by a fresh code-reviewer agent with project-security-review, reading dt-kdl at the pinned v0.35.0. Disposition: approve.

All four findings of the first review are fixed:
1. MAJOR fixed: one_value_refusal (lib/workspace-core/src/machine.rs:500-527) refuses each entry of Loaded::duplicates that has a rule of one value, with the place through Duplicate::fault, and refuses a node whose text does not parse (fails closed). ws-netd refuses every duplicate (config.rs:137-142); networks.kdl leaves out only network and its children, whose repeats Networks::parse refuses. dt-kdl v0.35.0 lists the duplicates of a `replace` layer and of a block added whole. The three tests are present (config.rs:354-383, networks/tests.rs:598-614). DES-0025 8582-8596 and the doc comment of one_value are corrected.
2. MINOR fixed in 82701ff1: MAN-0014 13306-13312 states the refusal, also with `replace`. (4b5d5518 did not change that sentence.)
3. MINOR fixed in the next message, without an amend.
4. NIT fixed: networks.rs:35-55 builds a rule for every entry of TIMING_SETTINGS.

New findings, all NIT, for a later task:
- daemon/ws-netd/src/config.rs:358 and :372: the two new tests read a site file without timing and a complete limits block, so before the fix they failed for another reason; give them complete files and add a positive control with one users node (TST-37, TST-38).
- machine.rs:493-496: the doc comment of one_value_refusal states that it reads only the duplicates the merge did not combine; it reads all, and callers call site_refusal first.
- machine.rs:469-470: the doc comment of site_refusal still states that nodes of a block added whole are no duplicate.
- DES-0025:578: the 0.221 revision row states "only in grants.kdl and usb-devices.kdl", but networks.kdl also accepts repeated allow nodes in a network.

Ran: check_commit_message.py on 82701ff1 (exit 0), prose-lint --changed 82701ff1~1 (exit 0); DES-0025 0.221 matches _index.yaml and INDEX.adoc. Not run: cargo, the tests, clippy, the mutation check; the approval rests on reading the code.

Reviewed up to: 82701ff14638381ea0bcf99583fc2cd2b5825dd4
