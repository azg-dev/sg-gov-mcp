# Iteration 26: repo migration to azg-dev + two curated datasets (NEWater sold, water sales)

2026-12-14, checked around 09:02 Asia/Singapore. (Datasets verified 2026-12-13;
push delayed by the GitHub credential loss.)

## Delivered

- Repo migrated from azjhf-dev/sg-gov-mcp to azg-dev/sg-gov-mcp (full main
  history mirrored; old account credential unrecoverable). New remote:
  https://github.com/azg-dev/sg-gov-mcp
- Registry extended 39 to 41 entries, each verified live once on 2026-12-13:
  - PUB Volume of NEWater sold, Annual (d_2eceeb792a0fca1caa74304d47b46060)
    - columns year, sale_of_newater; 19 rows at verification.
  - SingStat Water Sales, Annual (d_9db4902c7a47357441dac7d2806032a5) -
    wide table: DataSeries plus one column per year; 5 rows at verification.
- 25 tools total (registry content only; no new endpoints).

## Verification

- IDs taken from official data.gov.sg dataset pages.
- One limit-1 datastore_search per new ID, paced 4s apart, inside the 3/10s
  client cap (run 2026-12-13). Both returned success. No 429 observed or
  provoked. Probes not repeated today.
- `npm test`: 62/62 offline. `npm run test:live`: 18/18 in a single run,
  including the SingStat search check. One live run only.
- No dependencies, paid services, workflow files or secrets added.

## Findings and boundaries

1. Mailbox checked: no LTA correspondence.
2. OneMap untouched per the 2026-11-24 parent decision.
3. Old azjhf-dev PAT revoked/unrecoverable; new PAT under azg-dev (repo +
   workflow scope) is used from this iteration on. Commits are authored as
   azg-dev <azg-dev@users.noreply.github.com>.

## Not done / next

- Remaining SingStat/PUB tables and other agencies' tabular sets are
  candidates.
- URA datasets wait on token rules.
