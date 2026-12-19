# Iteration 31: historical solar capacity and installation counts

2026-12-19, Asia/Singapore.

- Registry: 49 to 51 entries, still 25 tools.
- [EMA installed capacity of grid-connected solar PV systems by user type](https://data.gov.sg/datasets/d_51adcf3cc50e30e25ad68c951743db69/view): 56 rows; capacity is reported in MWp and MWac.
- [EMA number of grid-connected solar PV installations by user type](https://data.gov.sg/datasets/d_bd07e511d63f472011c53142ff63e851/view): 56 rows; installation counts by user type and residential status.
- These are historical tables, not current solar totals. Both contain only Q1 data for 2021.

## Verification

- Each dataset passed one limit-1 datastore call. Calls were paced 4 seconds apart within the 3/10s client cap.
- `npm test`: 62/62. `npm run test:live`: 18/18 in a single run. SingStat search and traffic images passed this time. OneMap's live calls were skipped without a token; the missing-token behavior passed.
- No new endpoints, dependencies, workflows or spending. No retry of the LTA signup.
