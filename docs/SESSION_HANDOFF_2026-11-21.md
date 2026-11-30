# Session handoff — 21 November 2026

Read this first in a new conversation. It covers the sessions of 15–30 November 2026 (E411 to E439) and
everything still open. The next work is the DASH-R8 plan (28 Nov, section 4). Older history stays in [the main handoff](HANDOFF_2026-11-09.md), the
[master roadmap](ELCOMPUTER_MASTER_ROADMAP.md), `PROJECT_STATE.md` and `CODEX_HANDOFF.md`.

This repository is **public**. Server access, keys and other private details are in
`logs/HANDOFF_PRIVATE_2026-11-09.md` (git-ignored). Never copy them into tracked files.

## 1. Live now

| Item | Value |
|---|---|
| App release | `44964919dfe245b5` (release99, E439, one migration), installed 30 Nov 09:56 UTC |
| Source | `80ca9d8` on `product-modern` in `../product-modern-20261107/source` (local, not pushed) |
| Database schema | 166, latest migration `20261130100000_store_market` (E439) |
| Rollback | point `current` at release98 `2e65522e009ed7cd` and restart (the database can stay at 166); E428's database steps are in `docs/staff-two-step.md` (app repo) |
| Docs branch | `claude/handoffs-20261108` in this checkout (local, not pushed) |
| Server drop-ins added this session | `zz-shutdown.conf` (`NITRO_SHUTDOWN_TIMEOUT=5000`), `zz-google-signin.conf` (Google client ID) |
| Monitor | WARNING with the usual payment-verification exceptions; no critical alerts |

Nothing from this session is pushed. Pushing needs the owner to ask.

## 2. What this session shipped

| Entry | Release | What |
|---|---|---|
| E411 | release71 `fe19492976b6d80f` | DASH-R7B: the eleven Settings pages redesigned on the Dashboard kit |
| E412 | release72 `110af678bd4a95e2` | Bill logo fix |
| E413 | release73 `eb04b8939f536ec8` (schema 155) | Email > Templates (layout and built-in emails, EN/AR), Supabase Send Email hook route, Show Google sign-in switch |
| E414 | release74 `03177fdbf9e6de8a` (schema 156) | Cancel an order from Edit orders (ORDER-CANCEL-01) |
| OPS-RESTART-01 | server setting | Nitro waits at most 5 s on shutdown, so a release restart never overruns systemd's 30 s |
| E415 | release75 `30500193bb702bdb` | Google's own sign-in button (GOOGLE-BUTTON-01); turned on 19 Nov 14:40 UTC |
| E416 | release76 `c2a271c8f5c008f0` | Google button dark-mode fix (no white band behind Google's frame) |
| E417 | release77 `655cb98159cf8328` | DASH-R7C: one-page product editor, Add product on the same layout, Scan item unit on the kit |
| E419 | release79 `04d423144d6d8659` (schema 159) | PDC booking recovery (automatic check every 5 min, rebook once); delivered SMS and email (on) |
| E420 | release80 `90babf158301b480` (schema 160) | Product bundles: Products > Bundles, suggestions, automatic bundles, own prices or a bundle discount |
| E421 | release81 `5f5dd7fd92b64836` (schema 161) | DASH-R7D: order History, orders export, customer delete check, Returns and claims on the kit |
| E422 | release82 `6b9360355b9e4ad6` (schema 162) | DASH-R7E: Customers rankings, customer page, notes, abandoned carts, Inbox (proxy fix in E423) |
| E423 | release83 `b43be739c852327a` | Customer routes fix: customer page, notes, carts and Disable/Delete on `/api/admin-customers` |
| E439 | release99 `44964919dfe245b5` (schema 166) | Store currency and country settings, locked after the first order; one money formatter (MARKET-01a) |
| E438 | release98 `2e65522e009ed7cd` (app only) | Store wallet, discount code and checkout errors show on phones in Modern checkout (WALLET-MOBILE-01) |
| E437 | release97 `810f8f51438f3b0c` (schema 165) | Store name everywhere, brand color and store icon settings, neutral icons and copy (DASH-R8-3) |
| E436 | release96 `8f14bd3d9d2a7fcc` (schema 164) | System reset knows every table, Full works again; one store time zone (DASH-R8-2) |
| E435 | release95 `b42d7541092c146b` | Dashboard stability fixes: wallet amounts, lists, staff sign-in, menu permissions, coupons (DASH-R8-1) |
| E434 | release94 `027dabd7f5fad28c` | Left/right rename fixes: review message, footer text mapping, media preview (TEXT-RTL-01) |
| E433 | release93 `bf9f4b4e56305c39` | One pager for Dashboard lists (DASH-PAGING-01) |
| E432 | release92 `77c07ab00ac1f353` | One Dashboard notice for finished actions (DASH-NOTICE-01) |
| E431 | release91 `d37d6cd38d4d85ef` | Dashboard tables on phones (DASH-TABLES-01) |
| E430 | release90 `539bd51ba36f9631` | Kit confirm dialog and dialog buttons (DASH-CONFIRM-01, DASH-BUTTON-01) |
| E429 | release89 `f087508c80248dfe` | DASH-R7G: page heads and cards on the kit |
| E428 | release88 `3b8cdd9557903edc` (schema 163) | Two-step sign-in for staff (STAFF-LOGIN-01); E427 was the same release, stopped with no change |
| E426 | release86 `484fd6c53908d99d` | Dashboard dark mode pass (DASH-DARK-01) |
| E425 | release85 `434edfa36c1de012` | Arabic for 1,253 server and database messages (DASH-ERRORS-AR-01) |
| E424 | release84 `9f7e12ee215d739b` | DASH-R7F: top-bar search, products grid, Documents storage, images in Pages and Help, login page, plain errors |
| E418 | release78 `ff1f2476ba6ad41b` (schema 157) | Edit orders -> Delivered: close an order another courier delivered; Daftra records COD cash once; PDC untouched |

### Order cancel (E414), as the owner decided

- Edit orders > Cancel opens a review. The server refreshes the PDC status first.
- Refused when: the order is closed, the courier has the parcel (use Return), the booking is not reconciled,
  or it is a guest card order (refund at Paymob first).
- Card payments go back to the store wallet. The wallet part is refunded too, once.
- Daftra: the job deletes the invoice's payments, then the invoice. A missing invoice counts as done.
- The cancel email is sent (EN/AR). The cancelled SMS is sent only when that SMS rule is on.
- PDC's API has no cancel call. Staff cancel the AWB on PDC's site; the review shows it.

### Google sign-in (E415, E416)

- Google's screen now names **elcomputer.net**, not the Supabase address.
- The login page shows Google's own button (Google Identity Services popup). Its ID token goes to
  `supabase.auth.signInWithIdToken` with a fresh nonce. Supabase still owns accounts and sessions.
- The Supabase Google provider must stay on: its client ID checks the token. The Google Cloud client is the
  same "Web application" client; `https://elcomputer.net` is in its Authorized JavaScript origins.
- Keep the Supabase callback in the client's Authorized redirect URIs. The old redirect button returns
  if Google's script fails or the client ID is removed.
- Turn off: delete `zz-google-signin.conf`, `systemctl daemon-reload`, restart (timers paused).
- The built-in browser pane never shows Google's frame. Check it in Playwright Chrome instead.

### Questions answered (no change made)

- Faint line under the phone tab bar on iPhone: Safari 26's see-through toolbar strip starts there and the
  page shows through it. A solid white strip under Safari's bar is possible but needs an iPhone check.
- Supabase custom domain (paid) and Google brand verification were offered; the owner chose the Google button.

## 3. Waiting on the owner

1. SMS > Order notifications > **Order cancelled**: turn it on (it is off).
2. Email > Templates: turn on Supabase's **Send Email hook** and paste its secret (E413).
3. **PDC-UNCERTAIN-01**: the 12 Nov booking was released and rebooked on 21 Nov. The 14 Nov one (shown in the alerts
   bell) is too old for the automatic rebook: press Reconcile; if PDC has no booking, No booking at PDC, then book again.
4. Daftra jobs: press **Retry** on the cancelled-order job (the new code treats the missing invoice as done)
   and on the stock job.
5. Daftra test leftovers: empty the Daftra trash (draft invoice 434), then delete client 579.
6. For cancelled orders, cancel the AWB on PDC's site.
7. The owner's "normal tests" of E413, E414 and a real Google sign-in (E415/E416); signed in, open a customer page,
   add a note and open Abandoned carts (E423); try the top-bar search, the Products grid, Documents storage and an
   image in a page (E424); in Arabic, check that a Dashboard error shows Arabic (E425); switch the Dashboard to dark mode (E426); add an authenticator in Sign-in security, sign in again with the code, then decide on Team > Require two-step sign-in (E428); look over Products, Orders, Catalog, CRM, Support and Live chat (E429); try a delete and an order cancel question (E430); open Email, SMS, shipping tariffs and the media library on a phone (E431); save something and see the notice (E432); page through Orders and CRM tickets (E433); in Arabic, open a product's reviews; click beside a media preview to close it (E434); signed out, open a deep Dashboard link and check that sign-in returns to it, and save a coupon with a usage limit (E435); check Settings > Store details shows Time zone Africa/Cairo and that Home's today count matches Orders (E436).
8. Optional: Google brand verification, so Google shows the store name and logo.
9. Older, still open: Paymob mobile wallets wait for an online UIG integration ID; Apple Pay needs the
   Apple merchant setup (see memory notes and the roadmap).
10. Store wallet at checkout (29 Nov): Modern checkout hid it below 1024 px, with the discount code and quote
    errors (WALLET-MOBILE-01). Fixed in E438 (release98): the option sits in the Payment step at every width.
    Owner check: on a phone, sign in as a customer with a balance and open checkout. No switch exists.
    Customers with a balance tick "Use wallet balance" with cash, card or Apple Pay; it pays products only.
    Owner choices: tick it by default (WALLET-DEFAULT-01, app-only release), or widen what it pays in
    Settings > Payment methods > What the wallet can pay.

## 4. Next development

**Now (28 Nov): the DASH-R8 plan.** [DASHBOARD_R8_PLAN_2026-11-28.md](DASHBOARD_R8_PLAN_2026-11-28.md) sets the order
the owner approved: R8-1 stability fixes, R8-2 reset coverage and one store time zone, R8-3 brand (includes
AUTH-BRAND-01), MARKET-01a–c (currency, phones, regions, provider region, new-store setup), R8-4 copy, R8-5 navigation
(side menu only), then R8-6 to R8-9 screens. Each release needs the owner's words. R8-1 is live as E435, R8-2 as E436, R8-3 as E437 and MARKET-01a as E439. Next: MARKET-01b.

**R8-1 status (28 Nov): live as E435**, release95 `b42d7541092c146b` (commit `312403f`, app only, schema 163),
installed 19:56:27 UTC; verifies 19:56:45 and 20:06:55 passed. Local: `dashboard-stability` 14/14; regression set 745 pass /
20 fail against the live commit's 742 / 23 (no new failures). Contract: `docs/dashboard-stability.md` (app repo).

**R8-2 status (29 Nov): live as E436**, release96 `8f14bd3d9d2a7fcc` (commit `00855bf`, one migration, schema 164),
installed 10:02:58 UTC; verifies 10:03:16 and 10:10:24 passed. The reset knows every table and Full works again; the store
time zone (Africa/Cairo here) drives Home, Orders, CRM, reports and presets. Regression set 752 pass / 13 fail (eight
reset tests fixed). Contract: `docs/store-time-and-reset.md` (app repo). Left from R8-2: READ-REGISTRY-01 (the Nginx
read registry lists 80 of 114 admin GET routes; not used live). Next: R8-3 after the owner's words. Next migration
release copies `make-release96.py` and `rehearse-e436.mjs`; next app-only release copies `make-release95.py` with
predecessor `8f14bd3d9d2a7fcc`, base `00855bf`, schema 164.

**R8-3 status (29 Nov): live as E437**, release97 `810f8f51438f3b0c` (commit `39a7599`, one migration, schema 165),
installed 14:36:16 UTC; verifies 14:36:32 and 14:45:06 passed. The store name reaches the login, cart, messages,
after-sales, emails, bills and Daftra notes; Settings > Store details has Brand color and Store icon (both empty here).
The ELcomputer icons and homepage copy live in `deployments/elcomputer/overlay/` and the build copies them in.
`r8-store-brand` 11/11; no new failures. Contract: `docs/store-brand.md` (app repo). Owner check: open Settings >
Store details (Brand color, Store icon), the customer login and the cart. Next: MARKET-01a after the owner's words.
Next migration release copies `make-release97.py`, `build-release97.sh` (overlay step) and `rehearse-e437.mjs`; an
app-only release copies `make-release98.py` and `build-release98.sh` (predecessor `2e65522e009ed7cd`, base `ae68b9b`,
schema 165; E438, overlay step included). READ-REGISTRY-01 is on branch `read-registry` (`e500798`, not merged; Nginx only).

**MARKET-01a status (30 Nov): live as E439**, release99 `44964919dfe245b5` (commit `80ca9d8`, one migration, schema
166), installed 09:56:39 UTC; verifies 09:56:49 and 10:04:30 passed. Settings > Store details has Currency and Country
(EGP and EG here); both lock after the first order. 26 database functions use the store currency; one money
formatter serves the storefront, Dashboard, emails, bills, Daftra, Meta and JSON-LD. Paymob, Vodafone SMS and PDC
keep EGP (provider currency). Prices look the same; four Arabic date spots now use Latin digits. `market-currency`
6/6; full suite with no new failures against `ae68b9b`. Contract: `docs/store-market.md` (app repo). Owner check:
Settings > Store details and one order email. Next: MARKET-01b after the owner's words. Next migration release
copies `make-release99.py`, `build-release99.sh` and `rehearse-e439.mjs`; an app-only release copies
`make-release98.py` and `build-release98.sh` with predecessor `44964919dfe245b5`, base `80ca9d8`, schema 166.

**Now (26 Nov, after E434).** The owner plans the next fixes in a new conversation. Open items by ID (details in the
roadmap's 23 Nov review list):
- AUTH-BRAND-01: done in E437 (store name and brand color on the login page and cart). The one-line
  returning-customer note and the terms line at signup moved to R8-4.
- STAFF-LOGIN-01, the rest: an own address for the staff login, with its own image and welcome line.
- RESET-COVERAGE-01: system reset must cover the newer tables and functions (item 4 below).
- PDC-UNCERTAIN-01 follow-up and DAFTRA-PDF-01 (items 3 and 5 below).
- The owner's signed-in checks of E423–E434 (section 3, item 7).

Done this week: E428 staff two-step, E429 page heads, E430 kit confirm dialog, E431 tables on phones, E432 one notice,
E433 one pager, E434 rename fixes. The older numbered notes below are kept for history.

1. **DASH-R7C Product editor** — done as E417 (release77). The owner checks the live editor (Edit, Add, Scan item).
2. DASH-R7E done as E422 and E423; DASH-R7F done as E424 (release84); DASH-ERRORS-AR-01 done as E425 (release85, 1,253 messages); DASH-DARK-01 done as E426 (release86). The 23 Nov review items (DASH-R7G, DASH-CONFIRM-01, AUTH-BRAND-01, STAFF-LOGIN-01 and others) are in the roadmap's E426 entry. Next app-only release copies `make-release86.py`.
2a. STAFF-LOGIN-01 two-step sign-in: live as E428 (release88). Left from STAFF-LOGIN-01: an own address for the staff
   login and its own image and welcome line. Next migration release copies `make-release88.py` and runs
   `release-tools/rehearse-e428.mjs` first.
3. PDC-UNCERTAIN-01 follow-up: keep PDC's reply class when a booking ends uncertain.
4. RESET-COVERAGE-01: system reset must cover the newer tables and functions (`private.auth_email_hook`, the bundle tables, `customer_notes` too).
5. DAFTRA-PDF-01: Daftra's own invoice PDF cannot be fetched by API.
6. Stale tests that fail the same way on the live commit: `paymob-security` 3, `public-signup-readiness` 10
   (its harness lacks `createPasswordRecovery`), `ui-localization` 1. Known baseline failures:
   `dashboard-access` 1, `dashboard-reads` 1, `daftra-erp-database` 2, `quick-setup-progress` 1,
   `system-reset-compatibility` 8, `system-reset-database` 12; `private-packing-videos` needs ffmpeg.
7. Unknown until the first real card cancel: whether Daftra deletes an invoice that still has a payment.
8. The wallet switch (`wallet-switch-e399`) is for Paymob mobile wallets only, not the store wallet. Before its next use it must read the current release (release96 on 29 Nov) and expect schema 164.
9. Delivered SMS/email: done in E419 (on). PDC booking recovery: done in E419 (PDC-UNCERTAIN-01 follow-up).
11. DASH-R7D: done in E421. Give "Export orders" to staff who need it (Team). Status history starts 21 Nov 20:49 UTC.
10. Bundles: done in E420. The owner creates the first bundles; Paymob email drafted (wallets, valU, Pixel card and Apple Pay).

## 5. How releases work

**Latest migration release (30 Nov): E439.** Copy `release-tools/make-release99.py`, `build-release99.sh` and
`rehearse-e439.mjs` (predecessor `44964919dfe245b5`, base `80ca9d8`, previous artifact `release99/artifact`,
schema 166; ANCHORS check the live function text; run the rehearsal from the app worktree before apply).

**Latest app-only release (29 Nov): E438.** Copy `release-tools/make-release98.py` and `build-release98.sh`
(now with predecessor `44964919dfe245b5`, base `80ca9d8`, previous artifact `release99/artifact`, schema 166; the build copies
`deployments/elcomputer/overlay`). Then the steps below.

**Older pattern (26 Nov).** App-only: copy `release-tools/make-release94.py` and `build-release94.sh` as release95
(predecessor `027dabd7f5fad28c`, base `3108195`, previous artifact `release94/artifact`, schema 163); then
`build-release95.sh <commit>`, `qualify.mjs run first`, and `operator.mjs prepare`, `check`,
`approve '<owner words>'`, `apply` (once), `verify` twice. Migration releases copy `make-release88.py` and run
`release-tools/rehearse-e428.mjs <releaseNN/operator.mjs>` from an app worktree first. Local checks:
`release-tools/dev/` (build, the 54-file regression set and its baseline). The steps below are the older history.

App code: `../product-modern-20261107/source`. Work in a worktree branch (for example `work-dash-r7d`, now on
branch `dash-r7d-orders` at `017ffd4`); start new work from `product-modern`.

**App-only release** (copy `release-tools/make-release77.py` and `build-release77.sh` as release82: predecessor
`5f5dd7fd92b64836`, base `017ffd4`, previous artifact `release81/artifact`; lift every 156 to 161):

1. `release-tools/build-release82.sh <full commit>` (generate scripts, typecheck, build, package).
2. In `release82/`: `node qualify.mjs run first` → `COMPILED_RETAINED_ARTIFACT_PASS`.
3. `node operator.mjs prepare`, `check`, `approve '<owner words>'`, `apply`, `verify` (twice: the second
   after the next natural monitor run, every 5 minutes).
4. Fast-forward `product-modern`, then update the roadmap, both handoffs, the continuation brief and the plan.

**Migration release**: the `make-release81.py` pattern (from release78's scripts; several migrations allowed). List each patched
function in CHANGED; the operator hashes every other function.

Rules:
- Never rerun `apply`. Never edit a sealed `operator.mjs` or `remote.py`.
- If a sealed verify cannot run (no install receipt), use a read-only equivalent like
  `release74/verify-equivalent.mjs`.
- Run `verify` in the background: on 21 Nov it printed its result, then did not exit for about 10 minutes.
- A server setting change: a drop-in, `daemon-reload`, the seven worker timers paused, one restart, timers
  resumed. Templates: `../product-modern-20261107/release-tools/ops/ops-restart-01.py` and `google-signin-on.py`
  (run on the server with `python3 -I -`). `ops/live-google.mjs` checks Google's button on the live login page in
  Playwright Chrome; `ops/gis-origin.mjs` checks a client ID against the site origin without touching the server.
- Caddy: never `systemctl reload`. Change the Caddyfile and the monitor's `caddy_sha256` pin together,
  then one SIGUSR1. A Caddy change after `prepare` breaks that release's verify.

Node: `/Users/imac/Documents/ELcomputer/procurement-postgrest-correction-20261018/tools/node-v22.23.1-darwin-x64/bin/node`.
Browser tests need `COD_REVIEW_PLAYWRIGHT` and a built CSS folder (for example `release77/source/.output/public/_nuxt`);
see the private notes. Run them, and the operator steps that reach the server, with the command sandbox off: Chrome
does not start inside it. macOS has no `timeout`; use `node --test --test-timeout=...`. Running `run-suite` kills the shared test database (`pkill -f email-audit-pg`), so do not
run it while another suite runs.

## 6. Owner rules and preferences

- "Commit and build" means commit, build **and deploy** an app-only release. Still stop and ask for: a failed
  build, qualify or newly failing test; a migration or production setting change the owner did not name;
  payments or provider calls; any push.
- Each release and each production change needs the owner's words for that change.
- Anything touching Daftra, Paymob or PDC needs the owner's words.
- Read-only production scripts print only ids, statuses and counts. Never print secrets.
- Never open Confirm Orders live, run WordPress or PHP, or request `old.elcomputer.net`.
- Never special-case the owner or bypass RBAC/RLS. Never fake payments or test results.
- No keys, tokens, customer names, phones, emails, real order numbers or AWBs in tracked files.
- The owner is a developer: short technical reports are welcome.
- UI: creative but in the current theme colours; compact; no AI-looking captions or template stat cards;
  option cards instead of checkboxes; EN/AR, RTL, light/dark/system and phone widths always.
- Copy: short, natural sentences, usually under 12 words.
- Close any Chrome tabs you open. Avoid live chat on wide screens.
