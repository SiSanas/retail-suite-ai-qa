# Regression report — 2026-12-17 01:23
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~01:00
**Totals:** 0 run · 0 passed · 0 failed · 0 flaky · 17 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| (all 17 tests) | Login / app load | ENVIRONMENT | Expected the login page; navigation to the Base URL failed with net::ERR_HTTP_RESPONSE_CODE_FAILURE (Chromium error page, HTTP 404) on the first try and on one retry after 3 s. | [screenshot](../../artifacts/REG-login-env-down.png) |

No test could start, so every test is BLOCKED rather than failed. Likely causes: the proxy/app is down or the runner has no VPN. Decision (unattended run): stopped after one retry and did not try other hosts.

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261216-0953)
- New failures: none observed (nothing ran). Previously 16 PASS and 1 FAIL (REG-ART-07, known Reset bug).
- Fixed: none.
- Note: all 17 tests are BLOCKED, so this run says nothing about product health.

## Test data created
None.

## Could not automate / needs a human
Check that rsposmainproxy is reachable from the runner (VPN and proxy status), then re-run.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name | Articles | P1 | BLOCKED | 0 |
| REG-ART-02 | Quick search by GTIN | Articles | P1 | BLOCKED | 0 |
| REG-ART-03 | Quick search no match | Articles | P2 | BLOCKED | 0 |
| REG-ART-04 | Sort by name | Articles | P2 | BLOCKED | 0 |
| REG-ART-05 | Article details modal | Articles | P2 | BLOCKED | 0 |
| REG-ART-06 | Advanced search Article type | Articles | P1 | BLOCKED | 0 |
| REG-ART-07 | Advanced search after Reset | Articles | P1 | BLOCKED | 0 |
| REG-ART-08 | Advanced search Is on campaign | Articles | P2 | BLOCKED | 0 |
| REG-ASD-01 | Items with content switch | Articles | P3 | BLOCKED | 0 |
| REG-ASD-02 | Current/Future/Historical tabs | Articles | P2 | BLOCKED | 0 |
| REG-CMP-01 | Search campaigns | Articles | P1 | BLOCKED | 0 |
| REG-CMP-02 | Campaign status filter | Articles | P2 | BLOCKED | 0 |
| REG-CMP-03 | Campaign details | Articles | P1 | BLOCKED | 0 |
| REG-CMP-04 | Campaign tabs | Articles | P2 | BLOCKED | 0 |
| REG-HIE-01 | Search hierarchies | Articles | P2 | BLOCKED | 0 |
| REG-HIE-02 | Expand/collapse node | Articles | P3 | BLOCKED | 0 |
| REG-HIE-03 | Hierarchy details/Detail view | Articles | P2 | BLOCKED | 0 |
