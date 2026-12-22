+++
by = "dt-office"
at = 2026-12-22T01:04:32Z
+++

Automatic review of DT-CONFIG-TASK-0013 after its first send-back, by dt-office, of commits 851b274 and bf52e20.
bf52e20 fixes both findings: packaging/debian/control adds Breaks: dt-treemenu (<< 0.12.0) to dt-config-treemenu, packaging/arch/PKGBUILD adds conflicts=('dt-treemenu<0.12.0') in package_dt-config-treemenu, a component test checks both relations in their own stanza and function, and the changelog fragment states that the menu needs dt-treemenu 0.12.0 and cannot be installed beside an older one. The commit message states the test failed without the relations and the full test run passed; I did not run it. No findings remain.
Reviewed up to: bf52e203d6281c8633f23bfe7b0fc83d43db84a5
