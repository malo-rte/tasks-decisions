+++
by = "dt-office"
at = 2026-12-30T10:49:09Z
+++

The automatic review of DT-LAB-TASK-0040 (commits 3f1af4e and a81c183, code-reviewer and project-security-review in a fresh agent) found one MAJOR finding. The acceptance tests exist and pass (`cargo test --locked -p artifact-store -p dt-art`), and the path, link and signature checks are correct.

- MAJOR `lib/artifact-store/src/archive.rs:122-127` and `:160`: `Store::import` reads the archive with `tar::Archive::entries()`, which in tar 0.4.47 reads a GNU long-name (`L`), long-link (`K`) or PAX (`x`) header entry fully into a `Vec` before it returns the next entry. Nothing limits that size, and the bytes are read before the signature is checked; such a header can also be put before any later entry of a correctly signed archive, because the signature covers only the manifest. The reviewer reproduced it: a 92 KB `.tar.zst` whose first header is a long-name entry of 3,000,000,000 zero bytes made `dt-art import` reach 2.9 GB of resident memory before it exited 1, and under `ulimit -v 1500000` it exited with "out of memory". The module comment at lines 9-11 and the commit message state the limits for the disk, not for memory.
  Remedy: limit the bytes that the tar reader may consume, for example through a counting reader limited to MAX_MANIFEST plus MAX_SIGNATURE plus a few header blocks until the signature is checked, and then to the sum of the manifest's sizes plus 1024 bytes of headers per entry; or read with `entries_raw()`, accept `L` entries of at most 4096 bytes, and refuse `K`, `x` and `g`. Add a regression test with such an archive that asserts `StoreError::BadArchive` and a limited read.

Fix in the same change, from the same review:
- MINOR `archive.rs:321`: `unpack_file` names the scratch target in `StoreError::Corrupt`, a file that is removed when the import fails. Name the archive and the entry, as `archive.rs:139` does for the manifest, and assert the path in the test.
- MINOR `archive.rs:167` with `publish.rs:169-187`: an import writes each file twice, into `tmp/` and then into `objects/`, so a release of N GB needs 2N GB free, and a disk that fills during `adopt` leaves unlisted objects and empty folders. Unpack each file straight to an object scratch and rename it into `objects/`.
- MINOR `archive/tests.rs:224-266`: no test feeds a symbolic or hard link entry, a path with `..`, a manifest over MAX_MANIFEST or a signature over MAX_SIGNATURE, and a failed import's test checks only `releases/fw`, not `tmp/` and `objects/` (TST-17).
- NIT `archive/tests.rs:275`: assert `BadArchive` alone, not `Io` too (TST-38).
- NIT `signature.rs:281`: `trust` appends the key again on each `import --trust`; skip a key that the file already contains.
- NIT `archive.rs:84-87`: `export` reads each file twice; hash while writing.
- NIT `archive.rs:66-70`: when the folder of DEST does not exist, the error names the scratch file `.export-PID-N` instead of DEST.

Reviewed up to: a81c183f0a319633cecef02976e0bd1a85f3cbb3
