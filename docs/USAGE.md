# Usage

## Importing your holdings

Fill in [`server/src/sample-data/import-template.csv`](../server/src/sample-data/import-template.csv) (one row per purchase, called a "lot"):

| Account | Account Type | Ticker | Shares | Cost Per Share | Acquired On | Asset Class |
|---|---|---|---|---|---|---|
| My Brokerage | Taxable | VTI | 10 | 250.00 | 2025-01-15 | US_EQUITY |

- **Account Type:** Taxable (or Brokerage / Individual), Traditional IRA, Roth IRA, 401(k), HSA
- **Cost:** `Cost Per Share` or `Total Cost`. `$1,234.56` style is fine.
- **Dates:** `2025-01-15` or `01/15/2025`
- **Headers are flexible:** `Symbol`, `Quantity`, `Cost Basis Total` and `Date Acquired` also work, so many broker "lot details" downloads import without editing.

## Server commands

```bash
cd server
npm install
npm run dev                    # API at http://localhost:3001/api — no database install needed (uses PGlite)
npm test                       # run all tests (database tests run on PGlite, no Postgres install needed)
npm run demo:rebalance         # see the rebalancer on sample data
npm run demo:rebalance -- 5000 # same, investing $5,000
npm run demo:dividends         # 10-year dividend projection, DRIP off vs on
npm run demo:dividends -- 20   # same, 20 years
npm run demo:tax-loss          # tax-loss harvesting scan on sample accounts
npm run demo:import            # whole pipeline: CSV -> holdings -> rebalance, dividends, tax-loss
npm run demo:import -- my.csv  # same, with your own file
```

For the API and curl examples, see [API.md](API.md).
