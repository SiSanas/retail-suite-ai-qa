# Smoke report — 2026-11-29 00:47
**Verdict:** GO
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~04:00
**Totals:** 5 run · 5 passed · 0 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
None.

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (smoke-20261128-0231)
- New failures: none
- Fixed: none

## Test data created
None (all tests read-only).

## Could not automate / needs a human
Nothing. Notes:
- Login worked with the RS_USERNAME / RS_PASSWORD placeholders; store LIVS was picked via the filter and shown in the header.
- Known quirk seen again: after using the Articles menu the drop-down stayed open and blocked clicks on the page (SMK-ART-01). Moving the mouse onto the logo closed it.
- SMK-ART-01 step 3: the Prices section first showed only a collapsed heading; after expanding it the "Active price" column and Sales price 21.00 were visible. Treated as a pass because the expected result was observed.
- Test steps were read with the Read tool because a Bash command was denied by permissions; the `artifacts/` folder holds snapshot files only (no failure screenshots needed).

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 95s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 45s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | PASS | 30s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 30s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 25s |
