# TreasuryIQ | Upload data standard

1. Use synthetic or anonymised records only. Do not upload actual client or employer data.
2. Fill the four worksheets or edit the separate CSV templates. Keep row 1 headers unchanged.
3. Save each relevant worksheet individually as CSV UTF-8 (comma delimited). Do not upload the XLSX directly.
4. Ledger and bank require both files. Positive values are incoming funds; negative values are outgoing funds. Use the same sign on both sides.
5. Transactions: GBP integer pence. Balances and forecasts: GBP pounds, maximum two decimal places. No currency symbols or thousands separators.
6. Use one aggregated fund balance per entity. Protected funds must be restricted=true; own funds restricted=false and requirement=0.
7. Forecast requires exactly 13 unique weeks and exactly one unrestricted corporate entity in accounts.csv. No cross-entity pooling.
8. All fields are required, non-empty, max 200 characters each. File limit: 10 MB and 50,000 records. Numeric absolute limit: 1 trillion in the stated units.
9. Matching uses entity, account, reference, signed amount, beneficiary and dates within ±2 days. Duplicate references stay open.
10. Examples deliberately include a duplicate, a missing entry, an unposted entry and a protected-fund shortfall.
11. The upload workspace performs deterministic checks, not an FCA compliance assessment or retraining of ML models.

## Field dictionary

| File | Column | Format / requirement | Example |
|---|---|---|---|
| ledger / bank | ledger_id / bank_id | Unique ID in its respective file | L1 / B1 |
| ledger / bank | entity | Same fictional legal entity code in both files | INS |
| ledger / bank | account | Same account identifier in both files | INS-01 |
| ledger / bank | reference | Same transaction reference in both files | R1 |
| ledger / bank | date | Valid ISO date YYYY-MM-DD; matching tolerance ±2 days | 2026-12-01 |
| ledger / bank | amount_pence | Signed non-zero integer GBP pence. Inflow +, outflow −. £100 = 10000. | -10000 |
| ledger / bank | beneficiary | Same anonymised counterparty ID in both files | P1 |
| accounts | entity | One aggregated row per distinct entity | INS |
| accounts | name | Fictional entity display name | Example insurance entity |
| accounts | regime | Applicable regime label; own cash must be Own funds (or Own cash) | CASS 5 |
| accounts | requirement | Non-negative GBP pounds, up to 2 decimals; own funds must be zero | 100000 |
| accounts | resource | Non-negative GBP pounds, up to 2 decimals | 99000 |
| accounts | restricted | true for protected resources; false only for own funds | true |
| forecast | week | Exactly one row for each integer 1 through 13 | 1 |
| forecast | receipts | Non-negative expected GBP receipts, up to 2 decimals | 40000 |
| forecast | outflows | Non-negative expected GBP outflows, up to 2 decimals | 50000 |

Expected sample results: 2 unique matches (50% of ledger), 5 unresolved rows, £1,000 protected-fund shortfall, £500,000 opening corporate cash and £370,000 week-13 closing cash at 100% receipts and outflows.
