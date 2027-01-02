# Iteration 45: household income and inequality

2027-01-02, Asia/Singapore. Registry: 77 to 79 entries; 25 tools unchanged. Both tables are published by SingStat.

- [Gini coefficient among resident employed households, 2000 to 2025](https://data.gov.sg/datasets/d_1df2d1da575ce66014ae57c1022d1aa0/view): two series over year columns 2000 to 2025, the Gini coefficient itself and employment income per household member, both including employer CPF contributions.
- [Key indicators on household market income](https://data.gov.sg/datasets/d_dc0e274be68f70bf88d77a7ca2771883/view): 69 indicator series with year columns from 2015 to 2025. Market income is measured before government transfers and taxes, values are nominal, and the latest year is preliminary.

The two tables use different income concepts: the Gini table uses employment income including employer CPF, while the key indicators table uses market income. They are not directly comparable.

## Verification

- [Official keyless datastore quota](https://guide.data.gov.sg/developer-guide/api-overview/api-rate-limits): 4 requests per 10 seconds. Each new ID passed one `limit=1` request, spaced at least four seconds apart. Client cap remains 3 per 10 seconds per process. No quota-boundary testing.
- `npm test`: 62/62 offline. `npm run test:live`: 18/18 in one run. OneMap live calls were skipped; the missing-token check passed.
- No changes to upstream endpoints, dependencies or workflows.
