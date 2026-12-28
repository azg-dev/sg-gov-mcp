# Iteration 40: ageing population indicators and living arrangements

2026-12-28, Asia/Singapore. Registry: 67 to 69 entries; 25 tools unchanged. Both tables are published by SingStat.

- [Key indicators on the elderly](https://data.gov.sg/datasets/d_dd380a87c84d7bf73e1ca050b176370f/view): 55 indicator series in a wide table, with year columns from 1970 to 2026 at verification. Use `fields` to project `DataSeries` plus the years needed. The dataset page lists a 2023 publication period, but the data columns extend further.
- [Residents aged 65 and over by living arrangement and age group](https://data.gov.sg/datasets/d_45acf574880ac493ec638f72338e62d5/view): 42 series with year columns from 2010 to 2025. Census years are 2010 and 2020, the General Household Survey supplies 2015 and 2025, and other years come from the June labour force survey. Survey estimates carry sampling variability.

## Verification

- [Official keyless datastore quota](https://guide.data.gov.sg/developer-guide/api-overview/api-rate-limits): 4 requests per 10 seconds. Each new ID passed one `limit=1` request, spaced at least four seconds apart. Client cap remains 3 per 10 seconds per process. No quota-boundary testing.
- `npm test`: 62/62 offline. `npm run test:live`: 18/18 in one run. OneMap live calls were skipped; the missing-token check passed.
- No changes to upstream endpoints, dependencies or workflows.
