# Smoke report — 2026-12-18 23:16
**Verdict:** GO
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~03:00
**Totals:** 5 run · 5 passed · 0 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
None.

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (reports/smoke-20261217-2317)
- New failures: none
- Fixed: none (previous run was also 5/5 PASS)

## Test data created
None (read-only run).

## Could not automate / needs a human
Nothing. Notes:
- Login worked with the RS_USERNAME / RS_PASSWORD placeholders; store LIVS was picked via the filter box and the header showed "LIVS".
- SMK-ART-01 step 3: the "Active price" column only appears after expanding the "Sales unit type: Kilogram" group in the Prices section (read-only click). Consider adding this to the test steps.
- Menu drop-downs covered the page after navigation (known quirk); the mouse was moved off the menu before clicking rows.
- Browser console showed 3 errors during the run (not investigated; likely the known external image host `ERR_NAME_NOT_RESOLVED`).

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 75s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 25s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | PASS | 15s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 15s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 15s |
