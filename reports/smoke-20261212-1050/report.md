# Smoke report — 2026-12-12 10:50
**Verdict:** GO
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~03:00
**Totals:** 5 run · 5 passed · 0 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
None.

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Observations (not failures)
- SMK-ART-01: after opening 238 Banan, a toast "Error rendering report, contact administrator" appeared and the Report widget in the details panel showed "Loading... Error". It is outside this test's Expected results, so the test passed. Worth a human look.
- SMK-ART-01: the first Search click was blocked by the still-open menu drop-down (Known quirk). The mouse was moved off the menu and the search was submitted with Enter. This is not a product failure.

## Compared with previous run (smoke-20261211-1017)
- New failures: none
- Fixed: none (all 5 passed in both runs)

## Test data created
None (read-only run).

## Could not automate / needs a human
Nothing.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 90s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 40s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | PASS | 25s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 25s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 25s |
