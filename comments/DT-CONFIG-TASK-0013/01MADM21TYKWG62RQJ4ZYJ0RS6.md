+++
by = "dt-office"
at = 2026-12-22T00:57:40Z
+++

Automatic review of DT-CONFIG-TASK-0013 (851b274) by code-reviewer and document-reviewer.

MINOR (both reviewers):
- packaging/debian/control:98 and packaging/arch/PKGBUILD:151: /etc/treemenu/power.kdl contains only switch-user and logout and depends on the power.default.kdl of dt-treemenu 0.12.0, but the packages state that only as Recommends: dt-treemenu (>= 0.12.0) and an Arch optdepends, which apt and pacman do not enforce. On a machine with dt-treemenu 0.10 or 0.11, the power menu then shows only Switch User and Logout, and the person cannot lock, suspend, reboot or shut down from Waybar's power button. Fix: add Breaks: dt-treemenu (<< 0.12.0) to the Debian control and conflicts=('dt-treemenu<0.12.0') to package_dt-config-treemenu, with a component test that both package files contain the relation.
- changelog.d/DT-CONFIG-TASK-0013.md:7-8: state that treemenu must be 0.12.0 or newer.

Checked and in order: the two items have their own ids, the test asserts the exact list ["switch-user", "logout"], the menu starts its commands as argument arrays with no shell, and 30 tests of tests/component/test_treemenu_menus.py passed. The host check is DT-CONFIG-TASK-0064 by the developer's decision of 2026-12-22.
Reviewed up to: 851b274b611cfd15ef931e4a48ff4dde3eeec691
