# Iteration 41: divorces and divorce rates

2026-12-29, Asia/Singapore. Registry: 69 to 71 entries; 25 tools unchanged. Both tables are published by SingStat.

- [Key indicators on divorces](https://data.gov.sg/datasets/d_b9ed468278b4d0023e66e06c1c52253b/view): 15 indicator series in a wide table with year columns from 1980 to 2025 at verification.
- [Divorce rates](https://data.gov.sg/datasets/d_6e50a06c6be69b2f72ec0f4ab1cb5d84/view): 17 rate series over the same years. Series measure different denominators, such as per 1,000 residents or per 1,000 married persons, so read the series label before comparing values.

Both tables include annulments with divorces. Use `fields` to return only the years needed.

## Verification

- [Official keyless datastore quota](https://guide.data.gov.sg/developer-guide/api-overview/api-rate-limits): 4 requests per 10 seconds. Each new ID passed one `limit=1` request, spaced at least four seconds apart. Client cap remains 3 per 10 seconds per process. No quota-boundary testing.
- `npm test`: 62/62 offline. `npm run test:live`: 18/18 in one run. OneMap live calls were skipped; the missing-token check passed.
- No changes to upstream endpoints, dependencies or workflows.
