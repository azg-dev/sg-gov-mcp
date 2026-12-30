# Iteration 42: local food farms and local production

2026-12-30, Asia/Singapore. Registry: 71 to 73 entries; 25 tools unchanged. Both tables are published by SingStat from Singapore Food Agency data.

- [Licensed local food farms](https://data.gov.sg/datasets/d_ba0b5bd3c9de5570bcdc470a883a86c7/view): a single count series from 2019 to 2025 at verification. It counts licensed farms, which is not the same as production volume.
- [Local production](https://data.gov.sg/datasets/d_c02f75e7dd48f2e24f61e007033c28ca/view): five series covering seafood, vegetables, hen shell eggs, aquarium fish, and aquatic plants and tissue culture plantlets, with year columns from 1976 to 2025. Units differ between series, so read each label. The dataset page's file summary says nine rows; the datastore returns five series.

SFA took over the food-related functions of the former AVA, NEA and HSA on 1 April 2019, and NParks took over the plant and animal functions, which matters for series that span that date.

## Verification

- [Official keyless datastore quota](https://guide.data.gov.sg/developer-guide/api-overview/api-rate-limits): 4 requests per 10 seconds. Each new ID passed one `limit=1` request, spaced at least four seconds apart. Client cap remains 3 per 10 seconds per process. No quota-boundary testing.
- `npm test`: 62/62 offline. `npm run test:live`: 18/18 in one run. OneMap live calls were skipped; the missing-token check passed.
- No changes to upstream endpoints, dependencies or workflows.
