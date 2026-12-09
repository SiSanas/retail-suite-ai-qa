# Retail Suite nightly QA - 2026-12-09 04:49

| Suite | Total | Passed | Failed | Blocked | Skipped | Result |
|---|---|---|---|---|---|---|
| smoke | - | - | - | - | - | NO REPORT |
| regression | 17 | 0 | 0 | 17 | 0 | **FAIL** |

## Failures
- **smoke**: Claude did not produce results.csv. Check the log in the run artifacts.
- **REG-ART-01** Quick search by name returns partial name matches: BLOCKED ENVIRONMENT - Playwright MCP server failed to connect (CONNECTION_CLOSED); test not executed
- **REG-ART-02** Quick search by GTIN returns the article: BLOCKED ENVIRONMENT - Playwright MCP server failed to connect (CONNECTION_CLOSED); test not executed
- **REG-ART-03** Quick search with no match shows an empty-state message: BLOCKED ENVIRONMENT - Playwright MCP server failed to connect (CONNECTION_CLOSED); test not executed
- **REG-ART-04** Sort the article list by name ascending and descending: BLOCKED ENVIRONMENT - Playwright MCP server failed to connect (CONNECTION_CLOSED); test not executed
- **REG-ART-05** Article details modal shows read-only basic and store info: BLOCKED ENVIRONMENT - Playwright MCP server failed to connect (CONNECTION_CLOSED); test not executed
- **REG-ART-06** Advanced search filter by Article type = Deposit: BLOCKED ENVIRONMENT - Playwright MCP server failed to connect (CONNECTION_CLOSED); test not executed
- **REG-ART-07** Advanced search applies a filter entered after Reset: BLOCKED ENVIRONMENT - Playwright MCP server failed to connect (CONNECTION_CLOSED); test not executed
- **REG-ART-08** Advanced search filter Is on campaign = Yes: BLOCKED ENVIRONMENT - Playwright MCP server failed to connect (CONNECTION_CLOSED); test not executed
- **REG-ASD-01** Items with content switch shows or hides empty categories: BLOCKED ENVIRONMENT - Playwright MCP server failed to connect (CONNECTION_CLOSED); test not executed
- **REG-ASD-02** Current Future and Historical tabs show their content: BLOCKED ENVIRONMENT - Playwright MCP server failed to connect (CONNECTION_CLOSED); test not executed
- **REG-CMP-01** Search campaigns by name ID and with no match: BLOCKED ENVIRONMENT - Playwright MCP server failed to connect (CONNECTION_CLOSED); test not executed
- **REG-CMP-02** Campaign status filter includes Expired campaigns: BLOCKED ENVIRONMENT - Playwright MCP server failed to connect (CONNECTION_CLOSED); test not executed
- **REG-CMP-03** Open campaign details and filter its articles: BLOCKED ENVIRONMENT - Playwright MCP server failed to connect (CONNECTION_CLOSED); test not executed
- **REG-CMP-04** Campaign overview tabs load: BLOCKED ENVIRONMENT - Playwright MCP server failed to connect (CONNECTION_CLOSED); test not executed
- **REG-HIE-01** Search hierarchies by ID and with no match: BLOCKED ENVIRONMENT - Playwright MCP server failed to connect (CONNECTION_CLOSED); test not executed
- **REG-HIE-02** Expand and collapse a hierarchy node: BLOCKED ENVIRONMENT - Playwright MCP server failed to connect (CONNECTION_CLOSED); test not executed
- **REG-HIE-03** Open hierarchy details and switch to Detail view: BLOCKED ENVIRONMENT - Playwright MCP server failed to connect (CONNECTION_CLOSED); test not executed

Run: https://github.com/SiSanas/retail-suite-ai-qa/actions/runs/48223825542

## History (last 30 runs)

| Date | Suite | Total | Passed | Failed | Blocked | Verdict | Report |
|---|---|---|---|---|---|---|---|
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
| 2026-12-01T09:48:03 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261201-0940/report.md) |
| 2026-12-01T09:48:03 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261201-0936/report.md) |
| 2026-11-30T01:46:51 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261130-0146/report.md) |
| 2026-11-30T01:46:51 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261130-0135/report.md) |
| 2026-11-29T01:01:35 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261129-0101/report.md) |
| 2026-11-29T01:01:35 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261129-0047/report.md) |
| 2026-11-28T02:46:35 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261128-0237/report.md) |
| 2026-11-28T02:46:35 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261128-0231/report.md) |
| 2026-11-27T03:01:24 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261127-0253/report.md) |
| 2026-11-27T03:01:24 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261127-0249/report.md) |
| 2026-11-26T03:09:27 | regression | 17 | 15 | 2 | 0 | FAIL | [report](regression-20261126-0309/report.md) |
| 2026-11-26T03:09:27 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261126-0251/report.md) |
| 2026-11-25T03:51:13 | regression | 17 | 15 | 2 | 0 | FAIL | [report](regression-20261125-0342/report.md) |
| 2026-11-25T03:51:13 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261125-0337/report.md) |
| 2026-11-24T05:11:00 | regression | 17 | 15 | 2 | 0 | FAIL | [report](regression-20261124-0502/report.md) |
| 2026-11-24T05:11:00 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261124-0458/report.md) |
