# API

## Running the API locally

`npm run dev` in `server/` starts the API at http://localhost:3001/api and creates the database tables. Without a `DATABASE_URL`, it uses **PGlite** (real Postgres compiled to WebAssembly) and saves data in `server/.pglite/`. To use your own Postgres instead, copy `.env.example` to `.env` and set `DATABASE_URL`.

Try it with curl (`-c`/`-b` keep the login cookie):

```bash
curl -c c.txt -H 'Content-Type: application/json' -d '{"email":"me@example.com","password":"a long password"}' localhost:3001/api/auth/register
curl -b c.txt localhost:3001/api/portfolio/holdings
```

## Endpoints

All write requests must send JSON (`Content-Type: application/json`). Everything except `/api/health` and `/api/auth/*` needs you to be logged in.

| Method | Path | What it does |
|---|---|---|
| POST | `/api/auth/register` | `{ email, password }` → create user and log in |
| POST | `/api/auth/login` | `{ email, password }` → log in |
| POST | `/api/auth/logout` | end the session |
| GET | `/api/auth/me` | who is logged in |
| DELETE | `/api/auth/me` | `{ password }` → delete your account and all your data |
| GET / POST | `/api/accounts` | list / create `{ name, accountType, broker?, dripEnabled? }` |
| PATCH / DELETE | `/api/accounts/:id` | change (e.g. `{ dripEnabled: true }`) / delete with its lots |
| GET / POST | `/api/lots` | list / add one lot by hand |
| DELETE | `/api/lots/:id` | delete a lot |
| PUT | `/api/asset-classes` | `{ "VTI": "US_EQUITY" }` classify tickers |
| GET | `/api/import/formats` | supported file layouts |
| POST | `/api/import` | `{ files: [{ name, text }], dryRun? }` → preview, or save (all or nothing) |
| GET / PUT | `/api/targets` | target mix `{ targets: [{ assetClass, weight, preferredTicker? }] }` |
| GET | `/api/portfolio/holdings` | merged holdings with prices |
| POST | `/api/portfolio/rebalance` | `{ mode, newCash?, inflowStrategy?, minTrade? }` |
| POST | `/api/portfolio/dividends` | `{ years?, reinvestDividends?, ...growth rates }` |
| GET | `/api/portfolio/tax-loss?asOfDate=YYYY-MM-DD` | tax-loss scan |

## Errors

Errors always look like `{ "error": { "message": "...", "details": [{ "field": "...", "message": "..." }] } }`.
