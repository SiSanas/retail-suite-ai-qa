# Smoke report — 2026-12-16 09:42
**Verdict:** GO
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~02:30
**Totals:** 5 run · 5 passed · 0 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
None.

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (smoke-20261215-1512)
- New failures: none
- Fixed: none

## Test data created
None (all tests read-only).

## Could not automate / needs a human
- Navigation: to save time, tests other than SMK-ART-01 opened their pages by direct URL (same routes as the menu links) instead of using the hover menu. SMK-ART-01 used the menu link; the drop-down overlay blocked row clicks until the mouse was moved off it (known quirk).
- Durations are approximate.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 60s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 20s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | PASS | 15s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 10s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 10s |
