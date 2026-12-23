# Iteration 35: sport facility usage and participation

2026-12-23, Asia/Singapore. Registry: 57 to 59 entries; 25 tools unchanged. Both tables are published by SingStat and sourced from Sport Singapore.

- [Usage of Sport Singapore facilities](https://data.gov.sg/datasets/d_ed87f458933033c060cb5a548d1829d9/view): 15 series with annual columns from 2012 to 2025. Openings, closures and changes in capacity can affect comparisons across years. Only facilities managed by Sport Singapore are included.
- [Regular sport and exercise participation by sex](https://data.gov.sg/datasets/d_2d565f0c1a8edf09446939f61495a2e4/view): two survey-based rate series with annual columns from 2001 to 2024. This measures participation, not facility visits.

## Verification

- [Official keyless datastore quota](https://guide.data.gov.sg/developer-guide/api-overview/api-rate-limits): 4 requests per 10 seconds. Each new ID passed one `limit=1` request, spaced at least four seconds apart. Client cap stays at 3 per 10 seconds per process. No quota-boundary testing.
- `npm test`: 62/62 offline. `npm run test:live`: 18/18 in one run. OneMap live calls were skipped and the missing-token check passed.
- No changes to upstream endpoints, dependencies or workflows.
