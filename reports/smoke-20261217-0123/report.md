# Smoke report — 2026-12-17 01:23
**Verdict:** NO-GO (ENVIRONMENT)
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** 00:30
**Totals:** 0 run · 0 passed · 0 failed · 0 flaky · 5 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| (all 5 smoke tests) | Login / app load | ENVIRONMENT | Expected the login page; the Base URL returned HTTP 404 on two attempts (3 s apart), so login was impossible and all tests are BLOCKED. | [screenshot](../../artifacts/login-404.png) |

## Flaky (passed on retry)
None
## Auto-updated tests (please review)
None
## Compared with previous run
- Not compared: no test ran. Previous report: see git log (QA report 2026-12-16 09:54).
## Test data created
None
## Could not automate / needs a human
Check that the Retail Suite test server / proxy (rsposmainproxy) and VPN are up and that /retailsuite/store/ is deployed.
## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search stable article | Articles | P1 | BLOCKED | 0 |
| SMK-ART-02 | Advanced search by ID | Articles | P1 | BLOCKED | 0 |
| SMK-ASD-01 | Active store data loads | Articles | P2 | BLOCKED | 0 |
| SMK-CMP-01 | Campaigns list loads | Articles | P1 | BLOCKED | 0 |
| SMK-HIE-01 | Hierarchies tree search | Articles | P2 | BLOCKED | 0 |
