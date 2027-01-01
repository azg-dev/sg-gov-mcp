# Iteration 44: education and literacy indicators

2027-01-01, Asia/Singapore. Registry: 75 to 77 entries; 25 tools unchanged. Both tables are published by SingStat.

- [Indicators on education and literacy](https://data.gov.sg/datasets/d_a98f2ae027bf4442d7250d50505feabe/view): six series with year columns from 1960 to 2025 at verification. Literacy rates come from the Census of Population and the General Household Survey, so after 2021 they are only available at five-yearly intervals and most recent year columns are sparse.
- [Students and teachers in educational institutions](https://data.gov.sg/datasets/d_e24eb88daad6743854009265c61ee0d8/view): 71 series with year columns from 1985 to 2024. Student counts for primary, secondary and junior college levels exclude private schools. Teacher counts exclude headquarters staff, officers on leave or secondment, and those studying at NIE, while including part-time education officers.

## Verification

- [Official keyless datastore quota](https://guide.data.gov.sg/developer-guide/api-overview/api-rate-limits): 4 requests per 10 seconds. Each new ID passed one `limit=1` request, spaced at least four seconds apart. Client cap remains 3 per 10 seconds per process. No quota-boundary testing.
- `npm test`: 62/62 offline. `npm run test:live`: 18/18 in one run. OneMap live calls were skipped; the missing-token check passed.
- No changes to upstream endpoints, dependencies or workflows.
