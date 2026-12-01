# Deployment

Keel runs as one Vercel project (React app on Vercel's CDN, Express API as a Vercel Function) with PostgreSQL on Supabase.

```
Browser ──HTTPS──▶ Vercel (one project, root: server/)
                    ├─ /assets, /index.html ... React app, served from Vercel's CDN (server/public)
                    └─ /api/* ................. Express app (server/api/index.js) as one Vercel Function
                                   │
                                   └──TLS, verified──▶ Supabase PostgreSQL (transaction pooler, port 6543)
```

## How it's set up

- **One domain for site and API**, so the httpOnly login cookie works without any cross-site setup, and rate limiting sees each visitor's real IP.
- **Build:** `npm run build` in `server/` builds the React app into `server/public`. `vercel.json` sets the build up (framework preset "Other", output folder `public`): Vercel serves real files from its CDN first, rewrites `/api/*` to the Express function (Express still sees the original path), sends page URLs like `/overview` to `index.html` for client-side routing, sends a missing `/assets/*` file to Express for a real 404 (not HTML in place of JavaScript), and adds security headers (Content-Security-Policy, X-Frame-Options and others).
  - Why not Vercel's Express preset? It collects `public/` before the build command runs, so a website built during deploy never reached the CDN.
- **API answers are never cached** (`Cache-Control: no-store`), since they hold personal financial data.
- **Database user with limited rights:** the app connects as `keel_app`, not as the admin. It can read and write rows in Keel's tables, and can't create tables or manage roles (`server/db/supabase/app-role.sql`).
- **Row Level Security on every table** (migration 004). Supabase automatically puts a public web API in front of tables; with RLS on and no policies, that API can't read a row. The roles it uses also have every privilege revoked.
- **Encrypted and verified database connection:** `DATABASE_CA_CERT` holds Supabase's public root certificates (`server/db/certs/`), so the server only talks to a database with a certificate Supabase signed. TLS verification is never turned off.
- **Serverless-friendly:** the Supabase transaction pooler (port 6543) handles many short-lived function connections, and PGlite (dev only) is never loaded in production.

## Environment variables (Vercel)

| Name | Value |
|---|---|
| `DATABASE_URL` | `postgres://keel_app.<project-ref>:<password>@<pooler-host>:6543/postgres` (marked Sensitive) |
| `DATABASE_CA_CERT` | contents of `server/db/certs/supabase-ca-bundle.pem` |
| `DATABASE_SSL_MODE` | `verify-full`, or `verify-ca` if the pooler's certificate doesn't list its hostname |

`NODE_ENV` isn't needed: on Vercel (`VERCEL=1`) the app turns on production settings: secure cookies, trusting Vercel's proxy, and requiring `DATABASE_URL`.

## Database changes

New migrations go in `server/db/migrations/` (numbered). Run them against Supabase with `DATABASE_URL=<admin connection string> npm run db:migrate`; the `schema_migrations` table records which have run.
