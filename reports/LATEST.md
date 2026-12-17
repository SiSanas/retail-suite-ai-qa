# Retail Suite nightly QA - 2026-12-17 01:24

| Suite | Total | Passed | Failed | Blocked | Skipped | Result |
|---|---|---|---|---|---|---|
| smoke | 5 | 0 | 0 | 5 | 0 | **FAIL** |
| regression | 17 | 0 | 0 | 17 | 0 | **FAIL** |

## Failures
- **SMK-ART-01** Search the stable article by ID and open its details: BLOCKED ENVIRONMENT - Base URL returned HTTP 404
- **SMK-ART-02** Advanced search opens and finds an article by Article Id: BLOCKED ENVIRONMENT - Base URL returned HTTP 404
- **SMK-ASD-01** Active store data page loads with categories and details: BLOCKED ENVIRONMENT - Base URL returned HTTP 404
- **SMK-CMP-01** Campaigns list loads and finds the stable campaign: BLOCKED ENVIRONMENT - Base URL returned HTTP 404
- **SMK-HIE-01** Hierarchies tree loads and search shows the path to a node: BLOCKED ENVIRONMENT - Base URL returned HTTP 404
- **REG-ART-01** Quick search by name returns partial name matches: BLOCKED ENVIRONMENT - Base URL returned HTTP error; app unreachable
- **REG-ART-02** Quick search by GTIN returns the article: BLOCKED ENVIRONMENT - App unreachable
- **REG-ART-03** Quick search with no match shows an empty-state message: BLOCKED ENVIRONMENT - App unreachable
- **REG-ART-04** Sort the article list by name ascending and descending: BLOCKED ENVIRONMENT - App unreachable
- **REG-ART-05** Article details modal shows read-only basic and store info: BLOCKED ENVIRONMENT - App unreachable
- **REG-ART-06** Advanced search filter by Article type = Deposit: BLOCKED ENVIRONMENT - App unreachable
- **REG-ART-07** Advanced search applies a filter entered after Reset: BLOCKED ENVIRONMENT - App unreachable
- **REG-ART-08** Advanced search filter Is on campaign = Yes: BLOCKED ENVIRONMENT - App unreachable
- **REG-ASD-01** Items with content switch shows or hides empty categories: BLOCKED ENVIRONMENT - App unreachable
- **REG-ASD-02** Current Future and Historical tabs show their content: BLOCKED ENVIRONMENT - App unreachable
- **REG-CMP-01** Search campaigns by name ID and with no match: BLOCKED ENVIRONMENT - App unreachable
- **REG-CMP-02** Campaign status filter includes Expired campaigns: BLOCKED ENVIRONMENT - App unreachable
- **REG-CMP-03** Open campaign details and filter its articles: BLOCKED ENVIRONMENT - App unreachable
- **REG-CMP-04** Campaign overview tabs load: BLOCKED ENVIRONMENT - App unreachable
- **REG-HIE-01** Search hierarchies by ID and with no match: BLOCKED ENVIRONMENT - App unreachable
- **REG-HIE-02** Expand and collapse a hierarchy node: BLOCKED ENVIRONMENT - App unreachable
- **REG-HIE-03** Open hierarchy details and switch to Detail view: BLOCKED ENVIRONMENT - App unreachable

Run: https://github.com/SiSanas/retail-suite-ai-qa/actions/runs/49940966736

## History (last 30 runs)

| Date | Suite | Total | Passed | Failed | Blocked | Verdict | Report |
|---|---|---|---|---|---|---|---|
| 2026-12-17T01:24:25 | regression | 17 | 0 | 0 | 17 | FAIL | [report](regression-20261217-0123/report.md) |
| 2026-12-17T01:24:25 | smoke | 5 | 0 | 0 | 5 | FAIL | [report](smoke-20261217-0123/report.md) |
| 2026-12-16T09:54:12 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261216-0953/report.md) |
| 2026-12-16T09:54:12 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261216-0942/report.md) |
| 2026-12-15T15:26:55 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261215-1526/report.md) |
| 2026-12-15T15:26:55 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261215-1512/report.md) |
| 2026-12-14T09:14:22 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261214-0906/report.md) |
| 2026-12-14T09:14:22 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261214-0903/report.md) |
| 2026-12-13T08:53:32 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261213-0842/report.md) |
| 2026-12-13T08:53:32 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261213-0837/report.md) |
| 2026-12-12T11:01:27 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261212-1101/report.md) |
| 2026-12-12T11:01:27 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261212-1050/report.md) |
| 2026-12-11T10:32:48 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261211-1032/report.md) |
| 2026-12-11T10:32:48 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261211-1017/report.md) |
| 2026-12-10T08:55:24 | regression | 16 | 15 | 1 | 0 | FAIL | [report](regression-20261210-0847/report.md) |
| 2026-12-10T08:55:24 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261210-0843/report.md) |
| 2026-12-09T04:49:56 | regression | 17 | 0 | 0 | 17 | FAIL | [report](regression-20261209-0449/report.md) |
| 2026-12-09T04:49:56 | smoke | 0 | 0 | 0 | 0 | NO-REPORT | - |
| 2026-12-08T07:22:28 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261208-0722/report.md) |
| 2026-12-08T07:22:28 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261208-0712/report.md) |
| 2026-12-07T01:38:46 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261207-0138/report.md) |
| 2026-12-07T01:38:46 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261207-0125/report.md) |
| 2026-12-06T01:35:45 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261206-0125/report.md) |
| 2026-12-06T01:35:45 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261206-0025/report.md) |
| 2026-12-05T02:20:19 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261205-0209/report.md) |
| 2026-12-05T02:20:19 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261205-0205/report.md) |
| 2026-12-03T20:54:40 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261203-2048/report.md) |
| 2026-12-03T20:54:40 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261203-2044/report.md) |
| 2026-12-02T16:23:05 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261202-1615/report.md) |
| 2026-12-02T16:23:05 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261202-1611/report.md) |
