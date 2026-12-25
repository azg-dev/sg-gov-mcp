# Iteration 37: international trade in services

2026-12-25, Asia/Singapore. Registry: 61 to 63 entries; 25 tools unchanged.

- [Services exports by major trading partner and services category](https://data.gov.sg/datasets/d_bff5c93e3d5a7153df64a968afcc7d5b/view).
- [Services imports by major trading partner and services category](https://data.gov.sg/datasets/d_addeac819bfa848fdcc255dd6637484c/view).

Both SingStat tables come from the International Trade in Services Survey. Each contains 286 rows with year columns spanning 2000 to 2024 at verification. Specify `fields` to return only the years needed. Geographic aggregates and their members should not be added together.

## Verification

- [Official keyless datastore quota](https://guide.data.gov.sg/developer-guide/api-overview/api-rate-limits): 4 requests per 10 seconds. Each new ID passed one `limit=1` request with at least four seconds between calls. Client cap remains 3 per 10 seconds per process; no quota-boundary testing.
- `npm test`: 62/62 offline. `npm run test:live`: 18/18 in one run. OneMap live calls were skipped and the missing-token check passed.
- No changes to upstream endpoints, dependencies or workflows.
