# Smoke report — 2026-12-23 00:22
**Verdict:** GO
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~04:00
**Totals:** 5 run · 5 passed · 0 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
None.

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (smoke-20261222-0150)
- New failures: none
- Fixed: none (previous run was also 5/5 PASS)

## Test data created
None (all tests read-only).

## Could not automate / needs a human
Nothing. Notes on the run:
- Logged in with RS_USERNAME / RS_PASSWORD, store LIVS selected via the filter, header showed LIVS.
- In SMK-ART-01 the open menu drop-down intercepted the Search click (known quirk); the mouse was moved off the menu and the click was repeated. Not counted as a failure.
- The first "Banan" seen in SMK-ART-01 step 2 was only the search-box autocomplete; the pass is based on the result list showing `238 Banan` as the first row after Search.
- In SMK-ART-02 the Advanced search modal had already closed itself after Search, so the × was not needed.
- Console showed 3 errors (expected `ERR_NAME_NOT_RESOLVED` for the external test image host, per config/app.md).
- `artifacts/tmp-art02.md` and `artifacts/tmp-hie.md` are scratch snapshot files and can be deleted. No failure screenshots were taken.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 70s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 30s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | PASS | 25s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 25s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 20s |
