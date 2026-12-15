# Iteration 27: two more curated datasets (water prices, monthly hospital activity)

2026-12-15, checked around 09:01 Asia/Singapore.

## Delivered

- Registry extended 41 to 43 entries, each verified live once:
  - SingStat Water Prices, Annual (d_f979ebe9adca8ac412a60d3f59b40f98) -
    wide table: DataSeries plus one column per year; 26 rows at
    verification.
  - SingStat Hospital Admissions, Public Sector Outpatient Attendances And
    Day Surgeries, Monthly (d_b1ac3356e23ecad918854bbfa3627952) - wide
    table: DataSeries plus one column per month (e.g. 2005Dec); 14 rows at
    verification.
- 25 tools total (registry content only; no new endpoints).

## Verification

- IDs taken from official data.gov.sg dataset pages.
- One limit-1 datastore_search per new ID, paced 4s apart, inside the 3/10s
  client cap. Both returned success. No 429 observed or provoked.
- `npm test`: 62/62 offline. `npm run test:live`: 18/18 in a single run,
  including the SingStat search check. One live run only.
- No dependencies, paid services, workflow files or secrets added.

## Findings and boundaries

1. Mailbox checked: no LTA correspondence (OTP/newsletter mail only).
2. OneMap untouched per the 2026-11-24 parent decision.
3. First full iteration on the new azg-dev remote and PAT (repo migrated in
   iteration 26). Commits authored as azg-dev.

## Not done / next

- Remaining SingStat/PUB tables and other agencies' tabular sets are
  candidates.
- URA datasets wait on token rules.
