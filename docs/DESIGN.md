# Design decisions

The full set of design notes behind Keel. The [README](../README.md#engineering-highlights) has a short list of highlights.

- [Rebalancer](#rebalancer)
- [Dividends](#dividends)
- [Database](#database)
- [Tax-loss scanner](#tax-loss-scanner)
- [Import](#import)
- [API and login](#api-and-login)
- [Front end](#front-end)
- [Errors and testing](#errors-and-testing)

## Rebalancer
- **Engine is pure functions.** Business logic doesn't know about Express or Postgres, so it's tested quickly and reused anywhere, including in the browser for demo mode.
- **Money math in cents.** In inflow-only mode, the buys add up to exactly the new cash. Splitting $100 three ways gives $33.34 + $33.33 + $33.33, not $99.99, using the largest remainder method.
- **Inflow-only never overshoots a target.** All the dollar deltas add up to the new cash, so the underweight deltas add up to at least the new cash. Each class's proportional share is never more than its own delta. A random-portfolio test checks this over 300 cases.
- **The user picks how inflow cash is split:**
  - `PROPORTIONAL` (default): every underweight class gets a share sized by its gap. Simple, but a class with a small gap can still fall further behind in %, because the whole portfolio grows.
  - `BIGGEST_GAP_FIRST`: fill the biggest gap until it's level with the next one, then fill both together ("water-filling"). It ends as close to target as possible with the cash available. A random-portfolio test checks that it's never further from target than proportional.
- **Edge cases handled:** a new user with $0 invested (no divide by zero), inflow-only with $0 cash, target weights that don't add up to 100%, asset classes with no target, a holding with a missing price, and a class with no ticker to buy.

## Dividends
- **DRIP compounds on every payment.** A quarterly payer reinvests 4 times a year and a monthly payer 12 times, at that day's projected price, instead of once a year. A hand-checked test: $1/share per quarter on 100 shares gives $406.04 in year 1, not $400.
- **`??` instead of `||` for defaults.** `rate || 0.03` turns a real 0% growth rate into 3%, because 0 is "falsy" in JavaScript. `rate ?? 0.03` only fills in null or undefined. A test breaks if anyone switches it back.
- **Assumptions are inputs, not hidden constants.** Dividend growth (3%) and price growth (6%) can be set for the whole portfolio or per holding, and the result echoes them so the UI can show them next to the chart.

## Database
- **Accounts and lots, not one row per ticker.** Account type decides whether a loss can be harvested, and each lot has its own cost and date. The merged views (`account_holdings`, `user_holdings`) are built from lots, so there's one source of truth.
- **NUMERIC for money and shares, never FLOAT.** A test shows `0.1 + 0.2` is exactly `0.3` as NUMERIC and isn't as FLOAT.
- **The database enforces rules too:** shares > 0, weights between 0 and 1, known account types, upper-case tickers, a BUY must have shares and a price, and case-insensitive unique emails. Deleting a user cascades to their data.
- **Postgres price cache instead of Redis** for v1: one less service to run.
- **Schema tests run on PGlite** (real Postgres compiled to WebAssembly), so `npm test` needs no database server. Each test runs in a transaction that is rolled back, and bad-data tests use a SAVEPOINT so a failed insert doesn't break the rest of the test.

## Tax-loss scanner
- **Lot-level.** It finds a losing lot even when the whole position is up, and tells the user to use specific lot identification so the broker doesn't sell the wrong shares.
- **Only taxable accounts are scanned,** but **buys in every account count** for the wash-sale check, including IRAs (IRS Rev. Rul. 2008-5) and reinvested dividends.
- **Same-index funds are flagged** (for example VOO and IVV both track the S&P 500), and suggested substitutes track a different index. Two indexes can still be very similar (BND and AGG, for example), so suggestions are shown as "consider," not "safe."
- **Honest status:** `NO_RECENT_BUYS_FOUND`, not "safe." The app can only see the past 30 days, so it also gives a `doNotBuyBackBefore` date 31 days out and warns when DRIP is on.
- **Dates are handled as whole UTC days,** so daylight saving time and server time zones can't shift a 30-day window by one day.
- **Not covered yet:** a spouse's accounts, options, and splitting a partial wash sale by share count.

## Import
- **Adapter pattern.** Each file layout is one adapter with `detect`, `mapHeaders` and `parseRow`. Adding a broker format means adding one file; nothing else changes. v1 ships the app's own template, with loose header matching.
- **Bad rows don't stop the import.** Good rows are kept, and every problem in a bad row is reported at once with its line number ("Line 4: Shares: "abc" is not a number. Acquired On: "02/30/2025" is not a real date.").
- **Messy input is cleaned:** `$1,234.56`, accounting negatives `(12.50)`, `BRK.B` / `BRK/B` -> `BRK-B`, Fidelity's `SPAXX**`, Excel's invisible BOM, Windows line endings, and friendly account types ("Roth IRA" -> `ROTH_IRA`). Two-digit years are rejected because `1/2/24` is ambiguous.
- **Consistency checks:** one account name can't have two account types, a future purchase date is rejected, possible duplicate rows get a warning, and there's a 5,000-row limit per file.
- **papaparse** runs in Node and in the browser, so demo mode can import a file without uploading it.
- **Missing prices don't poison totals.** A ticker with no price is left out with a warning instead of turning every total into `NaN`.

## API and login
- **Login built from scratch:** bcrypt password hashes (cost 12), and a random 256-bit session token in an **httpOnly, SameSite=Lax** cookie. JavaScript in the page can't read the token, unlike a JWT in localStorage.
- **Sessions live in Postgres, stored as SHA-256 hashes.** Logout really ends the session (a test replays a copied cookie after logout and gets 401), and a leaked database backup can't be used to log in.
- **No account guessing:** a wrong password and an unknown email return the same message, and an unknown email still runs bcrypt against a dummy hash so the response takes the same time.
- **Passwords:** 10+ characters and at most 72 bytes, because bcrypt silently ignores anything after 72 bytes.
- **CSRF:** SameSite cookies, plus every write must be `application/json`, which a plain HTML form on another site can't send.
- **IDOR protection:** every SQL query is scoped to the logged-in user. Another user's id returns 404, the same as an id that doesn't exist. Tests prove user B can't read, change or delete user A's data, and fail if the user filter is removed.
- **Delete my account:** the password is asked again even though the user is logged in (re-authentication), so a computer left logged in can't be used to wipe the account. One `DELETE FROM users` removes everything through the schema's `ON DELETE CASCADE` rules: sessions, brokerage accounts, lots, transactions, target mix and asset classes, all in one statement. Tests check every table is empty for that user, a wrong password deletes nothing, a copied cookie stops working, other users are untouched, and the email can sign up again.
- **Mass assignment protection:** request bodies use `z.strictObject`, so extra fields like `userId` are rejected.
- **Rate limit** on login and register (20 tries per IP per 15 minutes). On serverless each instance counts separately, so a shared store would be the next step.
- **Errors:** a 500 never sends the real error to the browser (it's logged on the server). Validation errors from zod and from the engines become 400s with readable messages.
- **Import is all or nothing**, in one transaction. A file with any bad row saves nothing, and re-uploading the same file skips lots that already exist. Lots are inserted with one `INSERT ... SELECT unnest(...)` instead of thousands of single inserts, which matters on serverless time limits.
- **The browser sends "today"** for the tax-loss scan, because a UTC server is already on tomorrow's date for a user in US time zones in the evening.
- **One database interface, two engines:** `pg` in production and PGlite in dev and tests, both set to return the same types. DATE comes back as `"YYYY-MM-DD"`, because by default `pg` turns it into a JavaScript Date at local midnight, which can shift it by a day.
- **TLS stays verified.** The code never sets `rejectUnauthorized: false`. A provider certificate can be supplied in `DATABASE_CA_CERT`.
- **Testable app factory:** `createApp({ db, config, marketData })` doesn't open ports or databases itself, so 57 HTTP tests run against the real app on an in-memory Postgres in a few seconds.

## Front end
- **Demo mode with no server.** `demoApi` has the same methods and answers as `httpApi`, so no page knows which one it's using. It runs the server's own engine code (imported from `server/src` through a Vite alias), so demo numbers match the API exactly. A test checks the same figures as the server tests.
- **Shared analysis code.** `engine/analysis.js` is the single place that turns data into results, used by both the Express routes and the browser demo.
- **The demo stays true on any date.** The sample Roth purchase is always dated "14 days ago", so the wash-sale warning appears whenever someone opens the demo.
- **The allocation strip** is a segmented bar built from plain divs. Shares are printed only when they fit. Every part is keyboard-focusable with an accessible name, and there's a tooltip on hover or focus, a legend, and a table with the same numbers.
- **Colors checked with a color-vision validator.** The four asset-class colors stay distinguishable for common color blindness when combined with the strip's gaps and labels. Colors follow the class (bonds are always the same color) and never its position. A fifth class or more is grouped as "Other".
- **All text meets WCAG AA contrast** (4.5:1 or more). Gains and losses use a sign (+ or −) as well as color, and alerts have icons.
- **Dividend chart:** one y-axis, 2px lines, solid hairline grid, a legend plus a label at each line's end, a crosshair tooltip, and a table view. The chart library is lazy-loaded, which cut the main bundle from 737 KB to 323 KB.
- **No flicker:** while a page reloads, the old numbers stay on screen (dimmed) instead of flashing a spinner, and inputs are debounced so typing doesn't send a request per keystroke.
- **Accessibility:** a skip link, labels on every input, focus outlines, radio groups for choices, a real checkbox behind each switch, and reduced-motion support.
- **Tests:** 19 client tests, including a full run through the app (try the demo → overview → rebalance with "biggest gaps first" → leave), plus checks in real headless Chrome at desktop and phone widths.

## Errors and testing
- **Bad input throws `ValidationError`** with a message a user can read, so the API can return a 400 instead of crashing.
- **Tests are checked by breaking the code on purpose.** Each fix was reverted once to confirm a test fails.
