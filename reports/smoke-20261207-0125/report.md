# Smoke report — 2026-12-07 01:25
**Verdict:** GO
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~05:00
**Totals:** 5 run · 5 passed · 0 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
None.

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (smoke-20261206-0025)
- New failures: none
- Fixed: none (previous run was also 5/5 PASS)

## Test data created
None (read-only run).

## Could not automate / needs a human
Nothing. Note: `artifacts/SMK-ART-01-step3.png` is a leftover evidence screenshot from a passing step. I couldn't delete it (the command needed approval), so it can be removed.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 95s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 50s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | PASS | 30s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 35s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 30s |
