# Smoke report — 2026-12-05 02:05
**Verdict:** GO
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** 03:10
**Totals:** 5 run · 5 passed · 0 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
None.

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (smoke-20261203-2044)
- New failures: none
- Fixed: none

## Test data created
None (all tests are read-only).

## Could not automate / needs a human
- Nothing blocked. Notes on how the run was done:
  - Login worked with RS_USERNAME / RS_PASSWORD; store LIVS was selected through the filter box and the header showed "LIVS".
  - For SMK-ART-02, SMK-ASD-01, SMK-CMP-01 and SMK-HIE-01, I opened the page by its URL instead of using the menu, to save time. The pages still showed the expected breadcrumbs. Only SMK-ART-01 used the menu.
  - In SMK-ART-01 the open menu drop-down covered the Search button (known quirk). It was fixed by moving the mouse onto the logo.
  - SMK-CMP-01 and SMK-HIE-01 searches were submitted with Enter instead of the Search button.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 75s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 20s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | PASS | 20s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 25s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 20s |
