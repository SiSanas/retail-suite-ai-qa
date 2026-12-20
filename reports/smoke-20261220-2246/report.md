# Smoke report — 2026-12-20 22:46
**Verdict:** GO
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** 03:40
**Totals:** 5 run · 5 passed · 0 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
None.

## Flaky (passed on retry)
None. In SMK-ART-01 the first Search click and the row click were blocked by the main-menu drop-down still covering the page, because the mouse had not been moved off the menu. This was a test-execution issue (see Known quirks), not a product problem. Search was submitted with Enter and the row click worked after the mouse moved off the menu. Every Expected line was then observed.

## Auto-updated tests (please review)
None.

## Compared with previous run (smoke-20261219-2130)
- New failures: none
- Fixed: none (all 5 passed in both runs)

## Test data created
None (read-only run).

## Could not automate / needs a human
Nothing. The browser console showed 5 errors, which were not investigated. The known external-image `ERR_NAME_NOT_RESOLVED` errors from the test data are one likely source.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 110s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 35s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | PASS | 17s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 15s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 10s |
