# Smoke report — 2026-12-25 00:06
**Verdict:** GO
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~05:00
**Totals:** 5 run · 5 passed · 0 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
None.

## Flaky (passed on retry)
None. In SMK-ART-01 my first clicks on the article row hit the open Articles menu drop-down and its overlay (known quirk in `config/app.md`). I moved the mouse off the menu and the click worked. This was not a product failure.

## Auto-updated tests (please review)
None.

## Compared with previous run (smoke-20261223-2323)
- New failures: none
- Fixed: none (all 5 passed in both runs)

## Test data created
None (read-only run).

## Could not automate / needs a human
- Console shows Jasper report errors ("There was an error on the server", visualize.js on rsposmainproxy:8080) and a 404 for `jasper/overrides_custom.css`. They come from the report widget on the article details panel ("Report: Loading...") and are outside the smoke steps. Worth a look by a human.
- A stray screenshot `artifacts/SMK-ART-01-step3.png` was taken while diagnosing a slow-rendering panel. It is not a failure and could not be deleted without approval. It can be removed.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 150s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 30s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | PASS | 30s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 30s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 25s |
