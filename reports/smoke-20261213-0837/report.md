# Smoke report — 2026-12-13 08:37
**Verdict:** GO
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~05:00
**Totals:** 5 run · 5 passed · 0 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
None.

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (smoke-20261212-1050)
- New failures: none
- Fixed: none

## Test data created
None (read-only run).

## Could not automate / needs a human
- SMK-ART-01: the right-hand "Report" widget on the article details shows "Error" (it did the same in the previous run). It is outside the Expected results, so it did not affect the verdict, but someone may want to look at it. The browser console shows 4 errors from the same page.
- Login: store LIVS selected manually from the drop-down; header showed "LIVS".

## Notes
- First Search click in SMK-ART-01 was blocked by the open main-menu overlay (known quirk); it passed once the mouse was moved off the menu, so it is not counted as flaky.
- Navigating by pasting the hash URL did not change the page, so the menu was used for navigation.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 95s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 45s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | PASS | 30s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 30s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 25s |
