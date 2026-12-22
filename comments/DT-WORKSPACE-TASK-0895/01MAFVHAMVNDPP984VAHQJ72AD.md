+++
by = "dt-office"
at = 2026-12-22T21:46:49Z
+++

Second automatic review of commits bc09e176, 6e368496 and the fix 9e5fa6de by a fresh code-reviewer agent, reading the clone of next at 18c057ca. No binary was built and no test run: the review machine has no cargo.

Both findings of the first review are resolved. The wsmux test with_no_color_the_server_draws_each_key_as_its_name_in_brackets (tui/wsmux/tests/component_wsmux_server.rs:1651) starts wsmux serve with NO_COLOR=1 and fails when Config::load (config.rs:402) or picture.rs:189 drops the suite's keycaps. App::new of wsusb now requires the keycaps (app.rs:84), and its test reads them with Suite::of (component_wsusb_screen.rs:497). The half circle comes from dt_chars (component_wsusb_screen.rs:508). DES-0025 0.217 agrees with main.rs and App::new.

1. Minor, tui/wsmux/tests/component_wsmux_server.rs:1664-1671: the new test kills its wsmux serve child only after t.until(...) returns. When the brackets never appear, until panics, child.kill() never runs, and the server keeps running after the test while its socket folder is deleted with the tempdir (TST-9, TST-20). req_mux_069 kills its child before it asserts. Fix: let started_server return a guard that kills and waits on the child in Drop, as Workspaced does in tests/common/workspaced_program.rs:231, and use it in both tests.
