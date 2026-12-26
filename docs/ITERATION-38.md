# Iteration 38: air passenger arrivals and air cargo

2026-12-26, Asia/Singapore. Registry: 63 to 65 entries; 25 tools unchanged. Both tables are sourced from CAAS and published by SingStat, with annual columns spanning 1984 to 2024 at verification.

- [Air passenger arrivals by region or country of embarkation](https://data.gov.sg/datasets/d_7108df0b6844857ae8ebe664652ab99c/view): 20 series. Excludes passengers continuing on the same flight. From 1989, the figures are for Changi Airport only.
- [Air cargo discharged by region or country of origin](https://data.gov.sg/datasets/d_8b49aeca3d331c78a7ff8250351f351a/view): 21 series for Changi Airport, classified by flight origin. Excludes passenger baggage, diplomatic cargo and aircraft stores.

Both tables show only selected countries. Their values do not sum to the regional totals.

## Verification

- [Official keyless datastore quota](https://guide.data.gov.sg/developer-guide/api-overview/api-rate-limits): 4 requests per 10 seconds. Each ID passed one `limit=1` request with at least four seconds between calls. Client cap remains 3 per 10 seconds per process. No quota-boundary testing.
- `npm test`: 62/62 offline. `npm run test:live`: 18/18 in one run. OneMap live calls were skipped; the missing-token check passed.
- No changes to upstream endpoints, dependencies or workflows.
