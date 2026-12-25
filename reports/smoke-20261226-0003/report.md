# Smoke report — 2026-12-26 00:03
**Verdict:** GO
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~07:00
**Totals:** 5 run · 5 passed · 0 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
None.

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (smoke-20261225-0006)
- New failures: none
- Fixed: none

## Test data created
None (all tests read-only).

## Could not automate / needs a human
- Nothing blocked. Notes for test maintainers:
  - SMK-ART-02 step 1 says "reload the page". A reload always redirects to Home (`#/dashboards`), so the empty Advanced search form was obtained by opening Articles from the menu instead. Behaviour was the same; no test change made.
  - The open main-menu drop-down kept covering page content (a known quirk) until the mouse was moved to an empty area.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 190s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 40s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | PASS | 20s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 30s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 25s |
