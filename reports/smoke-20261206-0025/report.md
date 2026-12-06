# Smoke report — 2026-12-06 00:25
**Verdict:** GO
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~06:30
**Totals:** 5 run · 5 passed · 0 failed · 0 flaky · 0 blocked · 0 skipped

Note: the folder timestamp is UTC (taken from browser log times) because the `date` command was not permitted in this run.

## Failures
None.

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (reports/smoke-20261205-0205)
- New failures: none
- Fixed: none (all 5 passed in the previous run too)

## Test data created
None (read-only run).

## Could not automate / needs a human
Nothing. Observations: the Articles menu drop-down stayed open after clicking an Articles sub-item and blocked clicks on list rows until the mouse was moved off the menu (known quirk). Opening `#/articles/article` by direct URL redirected to Home, so tests were reached through the menu.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 95s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 25s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | PASS | 40s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 35s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 30s |
