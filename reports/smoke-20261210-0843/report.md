# Smoke report — 2026-12-10 08:43
**Verdict:** GO
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~03:00
**Totals:** 5 run · 5 passed · 0 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
None.

## Flaky (passed on retry)
None. (In SMK-ART-01 step 3 the first click on the `238 Banan` row was blocked by the still-open Articles menu drop-down, a known quirk. I moved the mouse off the menu and the click worked. Not an app failure.)

## Auto-updated tests (please review)
None.

## Compared with previous run (smoke-20261208-0712)
- New failures: none
- Fixed: none

## Test data created
None (read-only run).

## Could not automate / needs a human
Nothing. Login worked without MFA/CAPTCHA, and the header showed LIVS after store selection.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | ~45s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | ~25s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | PASS | ~25s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | ~25s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | ~20s |
