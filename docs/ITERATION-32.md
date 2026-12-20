# Iteration 32: household internet and residential broadband

2026-12-20, Asia/Singapore.

- Registry: 51 to 53 entries; still 25 tools. Both tables are published by SingStat and sourced from IMDA.
- [Household internet access by composition](https://data.gov.sg/datasets/d_66ad6d9200e5223a4773df8a615f0c5f/view): three data series, 2017–2024 at verification.
- [Residential wired broadband subscriptions](https://data.gov.sg/datasets/d_b49fbd986657ef23b60e905c5f039e88/view): one series, 2011–2025 at verification. It counts subscriptions, not households.

## Verification

- Each dataset passed one limit-1 datastore call, paced 4 seconds apart within the 3/10s client cap.
- `npm test`: 62/62. `npm run test:live`: 18/18 in one run. OneMap live calls were skipped without a token; the missing-token behavior passed.
- No new endpoints, dependencies, workflows, spending or LTA resubmission.
