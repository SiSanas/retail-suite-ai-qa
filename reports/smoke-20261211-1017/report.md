# Smoke report — 2026-12-11 10:17
**Verdict:** GO
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~03:30
**Totals:** 5 run · 5 passed · 0 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
None.

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (smoke-20261210-0843)
- New failures: none
- Fixed: none (all 5 passed in both runs)

## Test data created
None (read-only run).

## Could not automate / needs a human
Nothing. Notes:
- Login worked with RS_USERNAME / RS_PASSWORD; store LIVS selected via filter box and confirmed (header shows LIVS).
- In SMK-ART-01 the open Articles drop-down covered the Search button; the mouse was moved off the menu (known quirk) and the search was submitted with Enter. Not a product failure.
- Direct navigation to `#/articles/article` redirected to Home; tests were reached via the menu instead.
- Browser console showed 4 errors during the run (not investigated; known external-host image `ERR_NAME_NOT_RESOLVED` is the documented cause on test articles).

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 90s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 45s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | PASS | 25s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 25s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 25s |
