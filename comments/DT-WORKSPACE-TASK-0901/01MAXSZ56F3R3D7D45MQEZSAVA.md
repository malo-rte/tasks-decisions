+++
by = "dt-office"
at = 2026-12-28T07:48:47Z
+++

MAJOR finding of the lead's automatic review of commit e6de19ce of DT-WORKSPACE-TASK-0901.

wsidle still uses the first of two lines of three settings with one value, without a warning. `rules()` in `daemon/wsidle/src/settings.rs:117` has no rule for `review-of-crates lead`, `review-of-crates architecture` and `search-for-duplicates lead`. MAN-0014 lists all three (lines 14389, 14392 and 14397) with the default "not set", and the shipped `wsidle.default.kdl` leaves them out. The readers fetch them with `children.get(...)` (`settings.rs:879`, `:888`, `:975`), which returns the first node.

Failure scenario: a user's `wsidle.kdl` contains `review-of-crates { lead "first"; lead "second" }`. The merge keys the two nodes by their first argument and keeps both, the reader uses `"first"`, and the load returns no warning. The reviewer reproduced it in an export of the tree: `left: Some("first")`, `right: Some("second")`, `warnings []`. So the acceptance "every setting with one value is checked" is not met, and DES-0030 0.26 line 456 states something the code contradicts.

The test missed it because `a_second_line_of_each_setting_counts_with_a_warning` (`settings.rs:1131-1132`) passes `""` as the optional settings, and `assert_each_second_line_counts` finds only settings of the shipped file or of that text.

Fix:
- Add `one_value("lead")` and `one_value("architecture")` to `rules()`.
- In the wsidle test, pass an optional text with `review-of-crates { lead ...; architecture ... }` and `search-for-duplicates { lead ... }`, so the shared check fails when a rule is dropped.
- Check every other program whose test passes `""` for settings that its manual lists and its shipped file leaves out. The reviewer found no other such setting in the three manual tables it searched.

Reviewed up to: e6de19ce8ac5a0f2150b05439f845def9315c379
