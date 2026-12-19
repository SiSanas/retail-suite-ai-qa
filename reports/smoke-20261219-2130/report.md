# Smoke report — 2026-12-19 21:30
**Verdict:** GO
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~06:00
**Totals:** 5 run · 5 passed · 0 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
None.

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (smoke-20261218-2316)
- New failures: none
- Fixed: none

## Test data created
None (read-only run).

## Could not automate / needs a human
Nothing. Notes:
- The report folder timestamp is approximate (taken from browser artifact times, UTC), because the shell `date` command was not permitted in this run.
- The main-menu drop-down stayed open and blocked clicks after menu navigation. I closed it by clicking the page overlay element (`#overlay`), since no mouse-move tool was available. This is a test-execution workaround, not a product failure.
- The browser console logged a few errors during the run (not investigated; no test expectation was affected).

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 60s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 30s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | PASS | 25s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 30s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 25s |
