# Iteration 43: gazetted hotel statistics

2026-12-31, Asia/Singapore. Registry: 73 to 75 entries; 25 tools unchanged.

- [Hotel statistics, annual](https://data.gov.sg/datasets/d_a728577abbe4ff3f3409b9129be28a53/view): five series from STB, wide year columns 2016 to 2025 at verification. Figures cover gazetted hotels only. STB revised the historical coverage in November 2026 to align with its Stan analytics site, so older snapshots of these numbers may differ.
- [Annual gazetted hotels statistics](https://data.gov.sg/datasets/d_71c1e6a8e908c89c391382c45cf63b52/view): long format with three annual rows, 2013 to 2015. Columns are `period`, `max`, `paid`, `available`, `occupied`, `aor`, `rm_revenue`, `arr` and `revpar`. It fills the years before the SingStat annual table, so the two tables can be read together for a continuous series.

## Verification

- [Official keyless datastore quota](https://guide.data.gov.sg/developer-guide/api-overview/api-rate-limits): 4 requests per 10 seconds. Each new ID passed one `limit=1` request, spaced at least four seconds apart. Client cap remains 3 per 10 seconds per process. No quota-boundary testing.
- `npm test`: 62/62 offline. `npm run test:live`: 18/18 in one run. OneMap live calls were skipped; the missing-token check passed.
- No changes to upstream endpoints, dependencies or workflows.
