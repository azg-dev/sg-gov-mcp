# Iteration 33: public libraries and performing arts

2026-12-21, Asia/Singapore. Registry: 53 to 55 entries, with 25 tools unchanged.

- [National Library Board Library Reach Index, Collections And Loans, Annual](https://data.gov.sg/datasets/d_bf36da418f88e5485aff69079694ecef/view): SingStat publishes nine NLB series with year columns from 1960 to 2025. Coverage varies by series; `na` is not zero. Project `DataSeries` and the needed years for smaller responses.
- [Ticketed Attendance at Performing Arts Events](https://data.gov.sg/datasets/d_382a1672db493fedf7affd809588ae55/view): MCCY historical table, seven annual rows (2013 to 2019), with `year` and `attendance`. Includes both paid and complimentary tickets; it does not include non-ticketed attendance.

## Verification

- [Official datastore quota](https://guide.data.gov.sg/developer-guide/api-overview/api-rate-limits): 4 requests per 10 seconds keyless. Each new ID passed one `limit=1` call; calls were spaced at least four seconds apart and the client cap remains 3 per 10 seconds per process. No quota-boundary testing.
- `npm test`: 62/62 offline. `npm run test:live`: 18/18 smoke checks in one run. OneMap live calls were skipped; the missing-token check passed.
- No new endpoints, dependencies, workflows, spending or LTA resubmission.
