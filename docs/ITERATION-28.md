# Iteration 28: two more curated datasets (potable water tariff, industrial water tariff)

2026-12-16, checked around 09:20 Asia/Singapore.

## Delivered

- Registry extended 43 to 45 entries, each verified live once:
  - PUB Potable Water Tariff (d_115300b30ad253b0b38b5ecf24ef901f) - columns
    year, category, sales_of_potable_water; 28 rows at verification.
  - PUB Industrial Water Tariff (d_bab2ba9ae53292abd526f4476bfa4de5) -
    columns tariff_category, consumption_block, tariff_before_gst,
    tariff_after_gst, wbf_before_gst, wbf_after_gst; 1 row at verification
    (current schedule).
- 25 tools total (registry content only; no new endpoints).

## Verification

- IDs taken from official data.gov.sg dataset pages.
- One limit-1 datastore_search per new ID, paced 4s apart, inside the 3/10s
  client cap. Both returned success. No 429 observed or provoked.
- `npm test`: 62/62 offline. `npm run test:live`: 18/18 in a single run,
  including the SingStat search check. One live run only.
- No dependencies, paid services, workflow files or secrets added.

## Findings and boundaries

1. Mailbox checked: no LTA correspondence (GitHub/OpenRouter/MEGA OTP mail
   only, unrelated).
2. OneMap untouched per the 2026-11-24 parent decision.

## Not done / next

- Remaining SingStat/PUB tables and other agencies' tabular sets are
  candidates.
- URA datasets wait on token rules.
