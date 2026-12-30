# doctor-service provenance

- 2026-12-30 daily note flagged dns check hitting 15s deadline at
  3/134 hosts; re-check verified 130/134 checked, 5 canonical
  NXDOMAIN real (gmp-spike, gmp, noctis-remix, pentest,
  wanderlust).
- oz 2026-12-30: parallelise dns; full battery background;
  restricted/no tests in new shell; cron runs doctor regularly
  updating system store with last-good-at; terminal interacts with
  system service, requests kickoff, reports as tests come back;
  anything doctor could block remains pending until proper test
  returns; each test its own independent promise.
- oz 2026-12-30: nag at state-changing if async job that could
  prevent it still running, allow force with his approval.
- oz 2026-12-30: spec + build.
