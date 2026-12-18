# Iteration 30: electricity generation and fuel mix

2026-12-18, Asia/Singapore.

- Registry: 47 to 49 entries; tool count unchanged at 25.
- [EMA historical annual fuel mix](https://data.gov.sg/datasets/d_dec34f3ed7daeb6429c8d8b7c36852d2/view): 68 rows, with year, energy product and percentage. 2021 is partial (through June); Others includes solar from 2016.
- [SingStat monthly electricity generation](https://data.gov.sg/datasets/d_ae4afbaf5bc96bde19d8ce85810ab9f4/view): one wide row. Project only the months needed with `fields`.

## Verification

- One successful limit-1 datastore call per dataset, paced 4 seconds apart within the 3/10s client cap.
- `npm test`: 62/62. One `npm run test:live`: 16/18. SingStat search and traffic images failed; the smoke output did not establish their causes. Neither endpoint was re-probed. OneMap live calls remained skipped without a token.
- No new endpoints, dependencies, workflows or spending. No retry of the LTA signup.
