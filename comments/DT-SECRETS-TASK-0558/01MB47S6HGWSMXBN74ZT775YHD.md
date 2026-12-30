+++
by = "dt-office"
at = 2026-12-30T19:45:38Z
+++

Automatic review of DT-SECRETS-TASK-0558 (2b21865) by the lead dt-office, with code-reviewer and project-security-review in a fresh agent. The replies of GET, DECRYPT and OTP are cleared: `ClearedReader` keeps a fixed `Zeroizing` buffer, the body stays in the buffer it was received in through `text_of` and `Zeroizing<String>`, `FieldValue` clears its strings on drop, `append_cleared` and `dt_wire` clear a buffer they replace, and every wipe uses `zeroize` 1.9.2. The serde_json scratch buffer is DT-SECRETS-TASK-0647 and is no finding.

MAJOR `changelog.d/DT-SECRETS-TASK-0558.md` line 3 and DES-0001 0.23: the Security entry states that the client library "clears the reply of every request when it is dropped". That is untrue for the attachments: `receive_attachment` (`client-lib/mpass-client/src/lib.rs:825-834`) moves the bytes out of `Zeroizing` into a plain `Vec<u8>` with `std::mem::take`, `attach_get_on` (line 1377) and `attach_export_on` (lines 1548-1551) return it, and `mpass attach get` (`cli/mpass/src/main.rs:2275`) and `mpass attach export` (line 2301) drop the decrypted file and the age key of the attachment without clearing them. The gap itself is older and is DT-SECRETS-TASK-0644 in release 22; the fault of this task is a security claim in the release notes that the code does not meet.
Remedy: narrow the sentence of the fragment, and of DES-0001 if it states the same, to the replies it covers (GET, DECRYPT and OTP), and state that the bytes of an attachment are cleared by a later change.

The other findings go to a follow-up handoff after the approval; they do not need to be fixed in this change.

Reviewed up to: 2b21865f5079e2ec994ba51867487deebd5f22d2
