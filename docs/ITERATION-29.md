# Iteration 29: two more curated datasets (historical 24-hr PSI, electricity generation)

2026-12-17, checked around 08:49 Asia/Singapore.

## Delivered

- Registry extended 45 to 47 entries, each verified live once:
  - NEA Historical 24-hr PSI (d_b4cf557f8750260d229c49fd768e11ed) - columns
    24hr_psi, north, south, east, west, central; 109584 rows at
    verification (largest registry entry; use filters and small limits).
  - SingStat Electricity Generation And Consumption, Annual
    (d_3745e3aa98ff3c4bcfcb8e1f6dffef42) - wide table: DataSeries plus one
    column per year; 18 rows at verification.
- 25 tools total (registry content only; no new endpoints).

## Verification

- IDs taken from official data.gov.sg dataset pages.
- One limit-1 datastore_search per new ID, paced 4s apart, inside the 3/10s
  client cap. Both returned success. No 429 observed or provoked.
- `npm test`: 62/62 offline. `npm run test:live`: 18/18 in a single run,
  including the SingStat search check. One live run only.
- No dependencies, paid services, workflow files or secrets added.

## Findings and boundaries

1. Mailbox checked: no LTA correspondence (newsletter/OTP mail only).
2. OneMap untouched per the 2026-11-24 parent decision.

## Not done / next

- Remaining SingStat/PUB/EMA tables and other agencies' tabular sets are
  candidates.
- URA datasets wait on token rules.
