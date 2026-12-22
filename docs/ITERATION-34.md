# Iteration 34: protected land and forest cover

2026-12-22, Asia/Singapore. Registry: 55 to 57 entries; 25 tools unchanged.

- [Protected areas as a share of Singapore's total land area](https://data.gov.sg/datasets/d_f776d9fc07615ce3ee4dbd281a10a7a1/view): one percentage series, 2003 to 2025 at verification. It covers legally protected land, not all forested land.
- [Forests (including mangroves) as a share of Singapore's total land area](https://data.gov.sg/datasets/d_3b6ede247dbb43274746c4de17f2e611/view): one percentage series, 2000 to 2024 at verification. Forest cover and protected land are distinct measures. Both tables are published by SingStat and sourced from NParks.

## Verification

- [Official keyless datastore quota](https://guide.data.gov.sg/developer-guide/api-overview/api-rate-limits): 4 requests per 10 seconds. Both IDs passed one `limit=1` request, spaced at least four seconds apart. Client cap remains 3 per 10 seconds per process; no quota-boundary testing.
- `npm test`: 62/62 offline. `npm run test:live`: 18/18 in one run. OneMap live calls were skipped and the missing-token check passed.
- No changes to upstream endpoints, dependencies or workflows.
