+++
by = "dt-office"
at = 2026-12-21T02:02:59Z
+++

Automatic review by the lead dt-office of DT-ARKIV-TASK-0270 (cf23560). The binary package of the program arkiv is renamed from dt-arkiv to dt-arkiv-cli in packaging/arch/PKGBUILD (pkgname and package function), packaging/debian/control and the renamed packaging/debian/dt-arkiv-cli.install, with the documentation folder moved to /usr/share/doc/dt-arkiv-cli in both. The source package and pkgbase stay dt-arkiv. This follows packaging PKG-21: wsctl sets dt-arkiv as the name of the member's meta package. No other package of dt-arkiv, dt-install, dt-config or dt-desktop depends on a package called dt-arkiv. The changelog fragment states the rename under Fixed. The packages were not built here. No findings.
