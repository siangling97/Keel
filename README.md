# Keel

Keep your portfolio on course. Import holdings from several brokers, see how far they've drifted from your target mix, plan tax-smart rebalancing trades, project dividend income, and find tax-loss harvesting chances.

**Live app:** https://keel-delta-two.vercel.app (click **Try the demo** to explore with sample data, no account needed)

> For education only. This is not financial or tax advice.

**Stack:** React 19 + Tailwind CSS (Vite) · Express · PostgreSQL · Vitest
**Hosting:** one Vercel project (React app on Vercel's CDN, Express API as a Vercel Function) and PostgreSQL on Supabase.

![Keel overview: current mix vs. target, total value, and summary cards for drift, dividends and tax-loss harvesting](docs/images/overview.png)

![Tax-loss harvesting page: losses you could harvest, with wash-sale checks across all accounts including IRAs](docs/images/tax-loss.png)

## Run the app

Two terminals:

```bash
# 1. API (no database install needed: it uses PGlite)
cd server && npm install && npm run dev      # http://localhost:3001/api

# 2. Web app
cd client && npm install && npm run dev      # open http://localhost:5173
```

Click **Try the demo** to use the app with sample data and no account, or create an account to save your own portfolio.

## Deployment

```
Browser ──HTTPS──▶ Vercel (one project, root: server/)
                    ├─ /assets, /index.html ... React app, served from Vercel's CDN (server/public)
                    └─ /api/* ................. Express app (server/api/index.js) as one Vercel Function
                                   │
                                   └──TLS, verified──▶ Supabase PostgreSQL (transaction pooler, port 6543)
```

Site and API share one domain, so the httpOnly login cookie needs no cross-site setup. Build setup, database security, environment variables and migrations are in [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).

## Engineering highlights

- **Cent-exact money math.** Rebalancing buys add up to exactly the new cash (splitting $100 three ways gives $33.34 + $33.33 + $33.33) using the largest remainder method, and the database stores money and shares as `NUMERIC`, never `FLOAT`.
- **One pure-function engine, two front doors.** The rebalancing, dividend and tax-loss logic knows nothing about Express or Postgres, so the same code powers the API and the in-browser demo mode, and demo numbers match the server exactly.
- **Security built in.** Sessions are random tokens in `httpOnly` cookies, stored only as SHA-256 hashes; login takes the same time for a wrong password or an unknown email; every query is scoped to the logged-in user (IDOR tests prove one user can't touch another's data); and Row Level Security is on for every table.
- **Lot-level tax-loss harvesting.** It finds losing lots even when the whole position is up, and checks for wash sales across every account, including IRAs and reinvested dividends.
- **Performance and accessibility.** The chart library is lazy-loaded, cutting the main bundle from 737 KB to 323 KB, and all text meets WCAG AA contrast, with keyboard access and screen-reader labels throughout.

The full set of design decisions is in [docs/DESIGN.md](docs/DESIGN.md).

## Using the app

- **Import:** fill in [`import-template.csv`](server/src/sample-data/import-template.csv) (one row per purchase); many broker "lot details" downloads also import without editing.
- **Demo scripts:** `npm run demo:rebalance`, `demo:dividends`, `demo:tax-loss` and `demo:import` in `server/` run each feature on sample data.

Details are in [docs/USAGE.md](docs/USAGE.md), and the API endpoints with curl examples are in [docs/API.md](docs/API.md).

## Project layout

```
server/
  api/index.js       Production entry: Vercel runs this as the API function
  db/migrations/     PostgreSQL schema as numbered migrations (run once each, in order)
  src/app.js         Builds the Express app (database and settings are passed in)
  src/auth/          Register, login, logout, sessions
  src/routes/        API endpoints (thin: validate input, call the repository and engines)
  src/repositories/  All SQL, always scoped to the logged-in user
  src/db/            Database layer (pg or PGlite) and the migration runner
  src/market/        Price providers (sample prices now, live prices planned)
  src/import/        CSV import: parsing, cleaning, adapters
    importCsv.js     Reads files, collects row errors with line numbers
    normalize.js     Tickers, money, dates, account types
    adapters/        One adapter per file layout (template now; broker formats later)
  src/engine/        Pure business logic: no database, no HTTP. Easy to test.
    holdings.js      Lots + prices -> one holding per ticker
    rebalance.js     Rebalancing engine (inflow-only and full rebalance)
    dividends.js     Dividend projection + DRIP simulator
    taxLoss.js       Tax-loss harvesting scanner with wash-sale checks
    dates.js         Time-zone-safe calendar date helpers
    money.js         Cent-exact money helpers
    errors.js        ValidationError, which the API will turn into a 400 response
  src/sample-data/   Made-up portfolios for testing (not real prices)
  scripts/           Dev server and small demo scripts
  test/              Vitest tests
client/
  src/api/           httpApi (real server), demoApi (runs in the browser), session (who's using the app)
  src/components/    Layout, AllocationStrip, DividendChart, small UI pieces
  src/pages/         One file per screen
  src/lib/           Formatting, asset-class names and colors
  src/test/          Vitest + Testing Library tests
docs/                Design notes, deployment, API and usage guides
```

## Planned / Next

- Live market data with a price cache
- Broker-specific adapters (Fidelity, Vanguard, Webull)
- Production auth hardening: password reset by email, email verification at sign-up, and a rate limit shared across server instances
- "Download my data" (export) next to "Delete my account"
