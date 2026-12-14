# Smoke report — 2026-12-14 09:03
**Verdict:** GO
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~03:00
**Totals:** 5 run · 5 passed · 0 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
None.

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (smoke-20261213-0837)
- New failures: none
- Fixed: none

## Test data created
None (all tests read-only).

## Could not automate / needs a human
Nothing. Notes:
- Login worked with RS_USERNAME / RS_PASSWORD; store LIVS selected via filter and confirmed in the header.
- The main-menu drop-down stays open (covering page content) while the mouse rests on it; hovering the Extenda logo closes it (known quirk).
- Direct URL navigation to `#/articles/article` bounced to the dashboard; the menu was used instead.
- Console showed a few errors during the run; they are outside the Expected results and were not investigated.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 60s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 20s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | PASS | 12s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 12s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 8s |
