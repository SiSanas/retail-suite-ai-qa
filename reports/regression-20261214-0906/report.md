# Regression report — 2026-12-14 09:06
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** about 09:00
**Totals:** 17 run · 16 passed · 1 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| REG-ART-07 | Advanced search applies a filter entered after Reset | PRODUCT-BUG | Expected only "Banan" articles (about 8 rows) after Reset + Article Name=Banan, but the unfiltered assortment (3364 rows, first 237 Mellanmjölk) was listed, and again on the retry from a fresh page (first 10087 Recipe Article Test 2). | [screenshot](../../artifacts/REG-ART-07-step3.png) |

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261213-0842)
- New failures: none
- Fixed: none (REG-ART-07 still fails, as in every run since 2026-11-14)

## Test data created
None (all tests were read-only; no AUTOQA- records created).

## Could not automate / needs a human
Nothing. Notes:
- The main-menu drop-down stayed open after clicking Articles and blocked clicks on the list header (REG-ART-04). Hovering the logo and reloading the page cleared it (known quirk).
- Some pages were opened by direct URL (same host) instead of through the menu, to avoid the sticky drop-down.
- Evidence for a few steps (REG-ART-07 retry, REG-ART-08, REG-CMP-04, REG-HIE-03) was read from page text via a Playwright script rather than a snapshot.
- The unattended-run rule applied: no questions were asked.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name | Articles | P1 | PASS | 25s |
| REG-ART-02 | Quick search by GTIN | Articles | P1 | PASS | 20s |
| REG-ART-03 | Quick search no match | Articles | P2 | PASS | 10s |
| REG-ART-04 | Sort by name | Articles | P2 | PASS | 60s |
| REG-ART-05 | Article details modal | Articles | P2 | PASS | 40s |
| REG-ART-06 | Advanced search Article type = Deposit | Articles | P1 | PASS | 45s |
| REG-ART-07 | Advanced search after Reset | Articles | P1 | FAIL (PRODUCT-BUG) | 120s |
| REG-ART-08 | Advanced search Is on campaign = Yes | Articles | P2 | PASS | 30s |
| REG-ASD-01 | Items with content switch | Articles | P3 | PASS | 30s |
| REG-ASD-02 | Active store data tabs | Articles | P2 | PASS | 30s |
| REG-CMP-01 | Search campaigns | Articles | P1 | PASS | 40s |
| REG-CMP-02 | Campaign status filter | Articles | P2 | PASS | 75s |
| REG-CMP-03 | Campaign details | Articles | P1 | PASS | 40s |
| REG-CMP-04 | Campaign tabs | Articles | P2 | PASS | 40s |
| REG-HIE-01 | Search hierarchies | Articles | P2 | PASS | 25s |
| REG-HIE-02 | Expand/collapse hierarchy node | Articles | P3 | PASS | 40s |
| REG-HIE-03 | Hierarchy details and Detail view | Articles | P2 | PASS | 60s |
