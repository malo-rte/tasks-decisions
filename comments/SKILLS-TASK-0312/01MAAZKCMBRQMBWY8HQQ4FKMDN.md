+++
by = "dt-office"
at = 2026-12-21T00:21:39Z
+++

Automatic review by the lead dt-office of SKILLS-TASK-0312 (commits 11dc6a8 and 8c22917). The lead read the change: check-packaging reads the name of the project line of project.kdl and reports a binary package (Package of debian/control, pkgname of the PKGBUILD) with that name, as the new rule PKG-21 of the packaging skill states; Source and pkgbase may have it, and without project.kdl or its line there is no finding. PKG-19 keeps its finding, now also when PKG-21 applies. 8c22917 puts the skip mark of the UTF-8 read on its own line so that the mutation check does not mutate the encoding. The lead ran the packaging tests: 154 pass; test_a_failing_cargo_stops_the_check fails the same way on 11dc6a8^, because no cargo is installed in the lead's container, so the failure does not come from this task. The changelog fragment is in place. No findings.
