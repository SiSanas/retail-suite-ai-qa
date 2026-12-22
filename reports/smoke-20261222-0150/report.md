# Smoke report — 2026-12-22 01:50
**Verdict:** GO
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~04:00
**Totals:** 5 run · 5 passed · 0 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
None.

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (smoke-20261220-2246)
- New failures: none
- Fixed: none (previous run was also 5/5 PASS)

## Test data created
None (all tests read-only).

## Could not automate / needs a human
Nothing. Notes on the run:
- Logged in with RS_USERNAME / RS_PASSWORD, store LIVS selected via the filter, header showed LIVS.
- A full-page `browser_navigate` to a deep link redirects to Home; I navigated via the menu instead (session and store kept).
- The open menu drop-down intercepted clicks in SMK-ART-01 (known quirk); the mouse was moved off the menu and the click retried. Not counted as a failure.
- Two extra screenshots (`artifacts/SMK-ART-01-step3.png`, `artifacts/smk-art-02-modal-evidence.png`) were taken as evidence checks although not failures; they can be deleted. Console showed 3 errors (expected `ERR_NAME_NOT_RESOLVED` for the external test image host, per config/app.md).

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 60s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 75s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | PASS | 25s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 25s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 20s |
