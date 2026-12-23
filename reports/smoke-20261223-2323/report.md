# Smoke report — 2026-12-23 23:23 (approximate)
**Verdict:** GO
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~05:30
**Totals:** 5 run · 5 passed · 0 failed · 0 flaky · 0 blocked · 0 skipped

Note: the report folder time is approximate. The Bash tool was denied in this run, so `date +%Y%m%d-%H%M` could not be run. The time was taken from the browser log timestamps (UTC).

## Failures
None.

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (smoke-20261223-0022)
- New failures: none
- Fixed: none

## Test data created
None (read-only run).

## Could not automate / needs a human
- The open main-menu drop-down kept covering the page (known quirk). Search was submitted with Enter instead of the button, and the mouse was moved off the menu via `browser_run_code_unsafe` (a `page.mouse.move` only). Consider a note in the test cases.
- Console errors seen, not affecting the tests: Jasper report widget errors (`visualize.js`, host rsposmainproxy:8080) on the article detail panel, and a 404 for `assets/jasper/overrides_custom.css`.
- In SMK-ART-02 the Advanced search modal had already closed itself after Search, so no × press was needed.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 90s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 30s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | PASS | 25s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 25s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 20s |
