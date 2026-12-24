# Iteration 36: waste management and domestic disposal

2026-12-24, Asia/Singapore. Registry: 59 to 61 entries; 25 tools unchanged.

- [Waste Management And Overall Recycling Rates, Annual](https://data.gov.sg/datasets/d_daf568968ab40dc81e7b08887a83c8fa/view): 60 series with annual columns from 2000 to 2025. MSE and NEA data published by SingStat. Values are rounded to the nearest thousand tonnes or percentage point, depending on the series. From 2019, wood and horticultural material sent to certain facilities for fuel counts as recycled under the published definition.
- [Solid Waste Management - Total Domestic Waste Disposed of](https://data.gov.sg/datasets/d_aea2e18e0f8fdf9b4c51b0c441ffc625/view): NEA historical table, 16 annual rows from 2000 to 2015, with `year` and `domestic_waste_disposed`. Domestic disposal is narrower than total disposal.

## Verification

- [Official keyless datastore quota](https://guide.data.gov.sg/developer-guide/api-overview/api-rate-limits): 4 requests per 10 seconds. Each ID passed one `limit=1` request, spaced at least four seconds apart. Client cap remains 3 per 10 seconds per process. No quota-boundary testing.
- `npm test`: 62/62 offline. `npm run test:live`: 18/18 in one run. OneMap live calls were skipped and the missing-token check passed.
- No changes to upstream endpoints, dependencies or workflows.
