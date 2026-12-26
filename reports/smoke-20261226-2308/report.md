# Smoke report — 2026-12-26 23:08
**Verdict:** REVIEW
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~03:30
**Totals:** 5 run · 4 passed · 1 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| SMK-ASD-01 | Active store data page loads with categories and details | NEEDS-REVIEW | Step 2 expected Details to say "No batch is selected" on the Historical tab, but the grid listed batches (QuickExport, 12/11/26–12/26/26) and the first one was auto-selected, so Details showed "Articles (type of article changes)" and "Campaigns"; same after a retry. | [screenshot](../../artifacts/SMK-ASD-01-step2.png), [retry](../../artifacts/SMK-ASD-01-step2-retry.png) |

Likely cause: the previous run had no historic batches, so "No batch is selected" was shown. Batches now exist and the first is auto-selected. This could be data-driven or a UI behaviour change, so a human should decide whether the Expected line needs a branch for "batches exist". I did not edit it.

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (smoke-20261226-0003)
- New failures: SMK-ASD-01
- Fixed: none

## Test data created
None (read-only run).

## Could not automate / needs a human
- Opening a page by URL after login redirects to Home, so I navigated through the menu.
- The open menu overlay blocks clicks on the page. Hovering `#overlay` closes it.
- Extra screenshots `artifacts/evidence-asd-step1.png` and `artifacts/SMK-ART-01-step3.png` were taken by mistake for passing steps. I couldn't delete them without approval, so please remove them.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 75s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 30s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | FAIL (NEEDS-REVIEW) | 50s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 25s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 20s |
