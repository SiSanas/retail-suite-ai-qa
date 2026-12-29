# Smoke report — 2026-12-29 02:59
**Verdict:** REVIEW
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~05:00 (approx.)
**Totals:** 5 run · 4 passed · 1 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| SMK-ASD-01 | Active store data page loads with categories and details | NEEDS-REVIEW | Step 2: expected the Details panel to say "No batch is selected" on the Historical tab, but the newest batch (12/28/26 QuickExport) is auto-selected and its details are shown; same after reload. | [screenshot](../../artifacts/SMK-ASD-01-step2.png) |

The Historic changes grid and its columns (Approved datetime, Approved by, Number of articles) were shown as expected. Only the Details-panel line differs. It is unclear whether auto-selecting the first batch is intended, so the Expected line was not changed.

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (smoke-20261227-2329)
- New failures: none
- Fixed: none (SMK-ASD-01 still fails the same way)

## Test data created
None (read-only run).

## Could not automate / needs a human
- Decide whether SMK-ASD-01 should expect the first batch to be auto-selected (then update the test) or whether this is a product bug.
- Notes: the Articles drop-down stays open after a click until the mouse is moved off it, and then covers list rows. The run moved the mouse via a Playwright `page.mouse.move` call. Login and the LIVS store selection worked. Console errors for the external image host were ignored (see config/app.md).

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | ~110s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | ~40s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | FAIL (NEEDS-REVIEW) | ~60s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | ~35s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | ~30s |
