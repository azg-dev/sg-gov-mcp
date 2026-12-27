# Iteration 39: childcare and infant care capacity and enrolment

2026-12-27, Asia/Singapore. Registry: 65 to 67 entries; 25 tools unchanged.

- [Total places and enrolment for childcare](https://data.gov.sg/datasets/d_734ca14d3ac601a577189326af1b688a/view).
- [Total places and enrolment for infant care](https://data.gov.sg/datasets/d_aca378d80d90390d6776e6de442c4ac6/view).

Both tables are published by SingStat and sourced from ECDA. Each contains two series, places and enrolment, with annual columns from 2013 to 2025. The snapshots were taken on 31 December for 2013 to 2015, 31 October for 2016 to 2024, and 30 November for 2025. These are point-in-time counts, not annual totals.

## Verification

- [Official keyless datastore quota](https://guide.data.gov.sg/developer-guide/api-overview/api-rate-limits): 4 requests per 10 seconds. Each ID passed one `limit=1` request, with at least four seconds between calls. Client cap remains 3 per 10 seconds per process. No quota-boundary testing.
- `npm test`: 62/62 offline. `npm run test:live`: 18/18 in one run. OneMap live calls skipped; missing-token behavior passed.
- No changes to upstream endpoints, dependencies or workflows.
