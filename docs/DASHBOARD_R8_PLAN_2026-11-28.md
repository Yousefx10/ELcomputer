# Dashboard enhancement plan (DASH-R8) — 28 November 2026

## Context

The Dashboard began as an unstable Codex build and was fixed in passes (DASH-R1 to R7G, E429–E434). The owner
now wants it **stable**, with **no AI-looking captions**, and working under **any brand and market** without code
changes. This plan comes from a read-only audit of the live code (`3108195`, release94, schema 163) in
`../product-modern-20261107/source`. Each release still needs the owner's words.

**Owner choices (28 Nov):** full portability (brand **and** market: currency, country, phone, regions, time zone);
the side menu is the only navigation; stability first, then brand and market, then screens.

## What the audit found

**Stability (confirmed in code)**
- Wallet credit/debit rejects ordinary amounts: `Math.round(a*100) === a*100` fails for 19.99, 4.35, 8.20, 0.29
  (`components/dashboard/customers/WalletBlock.vue:52`, `server/api/admin-wallets/[id].post.js:16`).
- System reset is blocked for **every** scope: `catalog_private.reset_assert_coverage()` refuses about 30 tables
  added since 1 Nov (bundles, `customer_notes`, `order_status_events`, carts, wallets, SMS/Meta, bills, PDC recovery,
  `staff_sign_in_policy`, `auth_email_hook` …). About 22 of the "known" test failures come from this.
- Five different "today"s: Home summary and CRM use Riyadh (`admin-dashboard/summary.get.js:8`,
  `utils/crmDateTime.js`), Orders list/export use the server zone (`server/utils/adminOrders.js:43`), reports use
  the Live Chat zone, browser presets use UTC `toISOString()`.
- PDC settings save shows the notice "true"/"false" (`commerce/ShippingTab.vue:649`, misplaced `?`).
- Out-of-order replies overwrite newer ones: Orders queue/page, Documents folders and activity, Reports chart,
  shipping companies, gallery. The right pattern already exists in `composables/useProductListing.js`.
- Settings load **writes** default header links from the browser (`useDashboardSettingsPage.js:783-846`):
  duplicates when two staff open it; view-only staff see no links plus a raw RLS error.
- Dashboard cache and `active-erp` survive logout (`useDashboardCache.js`, `useAdminAccess.js:69`).
- A network blip counts as "not staff" (`useAdminAccess.js:63`); `isTwoStepRequiredError` is never used, so turning
  on "require two-step" breaks open sessions until reload.
- Menu vs route permissions disagree (Product links; `/dashboard/catalog` without a tab lands on Reviews and 403s).
- Coupon usage limit `0` becomes unlimited; `NaN` passes number checks; Arabic-Indic digits are rejected.
- Orders export loses the server's "narrow the dates" message; `paymob.frameTitle` missing in both locales.
- Stale tests: `paymob-security` 3, `public-signup-readiness` 10, `ui-localization` (regex part),
  `dashboard-reads`/`dashboard-access` (read registry lists 80 of 114 admin GET routes).

**Brand and market**
- Store name has one source, `site_settings.site_name` (`useSiteContent()`, `readPublicSeoDiscovery()`); menu, staff
  login, titles, SEO, header and footer use it. About 20 leaks don't: customer login (`pages/login.vue:289,293,300,345`),
  cart (`cart.vue:39`), account inbox sender, packing sender, after-sales states, shipping-payer label, Daftra notes,
  public AI text "…in Egypt".
- Emails (`brand_name`) and bills (`seller_name`) never fall back to `site_name`.
- No brand colour setting (`--brand` fixed in `appearance.css`), no store icon setting (ELcomputer favicons in
  `public/`), ELcomputer hero copy in shared `config/storefront-presentation.json`.
- Currency: `check (currency='EGP')` on 5 tables, EGP in recent function bodies, about 70 code lines, 24 local money
  formatters, `common.valueEgp` at 14 call sites, emails refuse non-EGP events, bill PDF prints EGP/ج.م.
- Phone: `^01[0-9]{9}$` in 9 database checks and about 20 code sites; SMS forces `+20`.
- Regions: 27 governorates inline in the address constraint and in `utils/egyptGovernorates.js`; city list in
  `utils/egyptDeliveryLocations.js`; `country:'Egypt'`/`'EG'` literals in checkout, Paymob and Daftra.
- Locale tags `ar-EG`/`en-EG` in 8 places. Paymob, PDC and Vodafone endpoints are Egypt-only.

**UI/UX and captions**
- Filler is mostly gone; jargon and hints remain: 135 `kit-hint`, about 20 captions under headings, provider internals
  on screen (Vodafone ticket `INC…`, `POST /api/webhooks/brevo`, "ExternalTrxId", "Run the latest SQL, then refresh
  this page" in about 10 files). 225 unused `quickSetup` strings; component names stored as copy.
- Template stat cards on Home (4), Stock view (5), Calls and tickets (3), Reports (3 stacked grids), Customer
  feedback (12), ERP overview (6). Several show 0 on error.
- About half the screens are on the kit. Off it: 13 page-level style sets, 83 raw selects, 26 raw checkboxes,
  12 "I confirm" checkboxes, blue/gray-950 primaries, a second accent `--dashboard-accent`.
- Empty looks the same as failed on Pages, SMS, Email, claims, transfers, Home stock, CRM stats.
- Leave guard only on the product editor, bulk edit, tariffs and Confirm Orders.
- In-page tab rows repeat the menu (Daftra ERP, Built-in ERP, Treasury, Store content side list, Payments
  "Methods and rules"); Email consent/SMS marketing tabs jump from Settings to Marketing; mixed names and Title Case.
- Lists capped with no pager: invoices (30), treasury (20), stock movements (40), returns (10).
- Media library stays left-aligned in Arabic (`assets/css/dashboard-files.css:13-19`).

## Rules for every release

- Labels name the thing. No caption under a heading. A hint only where a mistake costs money, stock or data.
  No provider internals, ticket numbers, routes or SQL instructions on screen.
- One accent (`--brand`), kit primary, kit inputs, switches or option cards, kit confirm dialog for risky actions.
- Every list: loading, empty and failed-with-Retry look different; latest-request guard; pager.
- Every form: dirty state, leave guard, busy button, server message through one error mapper (EN/AR).
- No store name, domain, currency, country, phone pattern or colour literal in `app/`, `server/`, `i18n/` or
  current SQL. Read the setting.
- EN/AR, RTL, light/dark/system, 390 px and 1440 px. Same requests and payloads unless the release says otherwise.

## Step 0 — record the plan (docs only)

Add the DASH-R8 and MARKET-01 task IDs below to the roadmap, both handoffs and the session handoff on
`claude/handoffs-20261108`. No app change.

## Releases in order

Sizes: S about a day, M two to three days, L a week. App-only releases copy the release94 pattern; migration releases
copy release88 and run `rehearse-e428.mjs` first.

### 1. R8-1 Stability fixes — app only, M

**R8-1 status (28 Nov): live as E435**, release95 `b42d7541092c146b` (commit `312403f`, app only, schema 163),
installed 19:56:27 UTC; verifies 19:56:45 and 20:06:55 passed. Local: `dashboard-stability` 14/14; regression set 745 pass /
20 fail against the live commit's 742 / 23 (no new failures). Contract: `docs/dashboard-stability.md` (app repo).
Next: R8-2 after the owner's words. Next app-only release copies `make-release95.py` (predecessor `b42d7541092c146b`,
base `312403f`).

- Shared helpers, then adopt them where the bugs are:
  - `useLatestRequest` (counter + AbortController, from `useProductListing.js`): Orders, Documents (folders,
    activity), Reports chart, shipping companies, gallery.
  - `adminFetch`: one auth-header helper and one error mapper (no raw FetchError/Supabase text; EN/AR). Replaces the
    20+ local `getAuthHeaders` and `errorText`/`failure`/`getErrorMessage` copies as screens are touched.
  - `parseAmount`: Arabic-Indic digits, comma decimals, rejects `NaN`, integer cents.
- Fixes: wallet amounts (client and server), PDC "true/false" notice, coupon limit `0`/non-integer, `getSiteLinks`
  read-only (defaults seeded by the server), cache and `active-erp` cleared on sign-in/out and keyed by admin id,
  network error ≠ "not staff" (keep the target page), two-step required → code step, menu/route permission
  alignment, Orders export error text, `paymob.frameTitle`, queue counts after an order update, English fallbacks
  ('Recently', 'Customer', `Order #`) through i18n.
- Tests: wallet amounts table, notice, latest-request browser test on Orders, permission alignment. Update the stale
  tests (`paymob-security`, `public-signup-readiness` harness, `ui-localization` regex).

### 2. R8-2 Reset coverage and store time zone — one migration, M

**R8-2 status (29 Nov): live as E436**, release96 `8f14bd3d9d2a7fcc` (commit `00855bf`, schema 164); verifies 10:03:16
and 10:10:24 passed. Done as planned, plus: Full reset works again (it clears SMS rows itself) and refuses first when
kept rows need another account. The store zone also drives reports and the packing video folder. The read registry
probe found the live proxy correct; the Nginx registry update is left as READ-REGISTRY-01.

- RESET-COVERAGE-01: register every table added since `20261101221000` in `reset_assert_coverage` and
  `server/utils/systemResetScopes.js`, each in its scope. New test: fails when a migration creates a table the reset
  does not know.
- STORE-TZ-01: `site_settings.store_timezone` (this deployment Africa/Cairo, seeded from Live Chat's
  `business_timezone`). One server day-boundary helper for the Home summary, Orders list/export, CRM, sales reports
  and PDC; one client date helper for presets and the treasury default. Riyadh and server-zone code removed.
- Read registry: compare `scripts/nginx/dashboard_read_policy.json` with the 114 admin GET routes and the live proxy
  (read-only probe: 401 reaches the app, 403 "Unavailable" is the proxy). Fix the registry or the proxy.

### 3. R8-3 Brand — one migration, M (AUTH-BRAND-01 and more)

**R8-3 status (29 Nov): live as E437**, release97 `810f8f51438f3b0c` (commit `39a7599`, schema 165); verifies 14:36:32
and 14:45:06 passed. Done as planned, except the customer-login copy (one returning-customer line, terms line at signup),
moved to R8-4. The ELcomputer hero copy and icons went to `deployments/elcomputer/overlay/`, copied in by the build.
Kept on purpose: stored identifiers listed in the app repo's `docs/store-brand.md`.
- Every leak reads `site_name` (login, cart, account inbox, packing sender, after-sales states, shipping-payer label,
  Daftra notes). i18n strings take `{store}`.
- Email `brand_name` and bill `seller_name` fall back to `site_name`.
- Store details gets **brand colour** (drives `--brand`, submit buttons, focus ring; contrast check on save; replaces
  `--dashboard-accent`) and **store icon** (one square upload; favicon, apple-touch and manifest from a route; neutral
  default icon in `public/`).
- Public AI text and homepage defaults come from `seo_site_title`/`seo_default_description`. ELcomputer hero copy
  moves from `config/storefront-presentation.json` to `deployments/elcomputer/` (or the database).
- Customer login: brand colour on submit, one returning-customer line, a terms line at signup.
- Neutral cookie and storage key prefix; old keys read once so nobody loses theme, language or cart.
- Guard test: fails on a brand literal in `app/`, `server/`, `i18n/`, `public/`.

### 4. MARKET-01a Currency and locale — one migration, L
- Market settings (new `private.store_market`, exposed through the site-content API): currency code (ISO 4217),
  currency label EN/AR (e.g. EGP / ج.م), price decimals, country code, locale region. This deployment: EGP, ج.م,
  current decimals, EG.
- **Lock:** currency and country cannot change after the first order or payment (server and database refuse with a
  plain message). Time zone can change.
- Database: the 5 `check (currency='EGP')` become `check (currency ~ '^[A-Z]{3}$')`; order, payment, wallet, coupon,
  report and SMS functions read `private.store_currency()` instead of `'EGP'`. Inventory the latest definition of
  every function (the E425 method). Existing rows stay EGP.
- Code: one `formatMoney` (client) and one server formatter used by emails, bill PDF, SMS, Meta feed, JSON-LD
  `priceCurrency`, AI text. Replaces the 24 local formatters and `common.valueEgp`; emails stop refusing non-EGP.
  `ar-EG`/`en-EG` come from the locale region (Latin digits kept).
- Paymob, coupons, shipping tariffs and Daftra compare with the store currency instead of `'EGP'`.

### 5. MARKET-01b Phones and delivery regions — one migration, L
- Phone rule in market settings: calling code, national mobile pattern, example. Stored numbers keep today's national
  format (no data rewrite). Client, server and database (`private.store_phone_ok(text)`) use the rule; SMS and
  WhatsApp build E.164 from the calling code. PDC keeps its own Egyptian check.
- `public.delivery_regions` (country, code, names EN/AR, sort), seeded with the 27 governorates. The address
  constraint checks against it (existing rows match). Checkout, address book and shipping zones read it.
  Settings > Shipping edits regions (add, rename, order; delete refused while in use).
- City suggestions become a per-country data file (`egyptDeliveryLocations.js` is the EG file); not validated in the
  database. `country:'Egypt'`/`'EG'` literals read the setting.

### 6. MARKET-01c Providers and new-store setup — app only (+ small migration if needed), M
- Paymob region setting (EG, SA, AE, OM) picks the API host; the frame CSP already lists them. Egypt-only providers
  (PDC, Vodafone SMS) show as available only when the country is EG. Needs the owner's words; no live payment test
  without approval.
- Quick Setup "new store" steps: store name, logo, icon, colour, currency, country, phone rule, time zone. Purchasing
  stays off until they are set. Fresh installs start empty (no ELcomputer defaults).
- Not included (each its own task): tax/VAT rules, several currencies in one store, languages beyond EN/AR, new
  couriers or payment providers for other countries.

### 7. R8-4 Copy and caption pass — app only, S
- Remove captions under headings and hints that restate the label; keep hints for money, stock and data.
- Provider internals and "Run the latest SQL" messages become one plain line; the detail goes to the log.
- Sentence case; delete unused strings (225 `quickSetup`, component names, `manage*`, `atAGlance`).
- Guard test: banned phrases ("Manage", "with ease", "at a glance", "Here you can", "allows you to"), text under
  `kit-panel-title`, Dashboard EN strings over 15 words outside an allow-list.

### 8. R8-5 Navigation: side menu only — app only, S
- Drop tab rows that repeat menu entries: Daftra ERP, Built-in ERP (its extra "Treasury" goes into the menu),
  Treasury, Payments "Methods and rules" (links to Settings > Payment methods). Store content's own side list becomes
  the shared `SettingsNav`. Tabs stay only for views inside one page (Open/Closed, List/Grid).
- Email consent and SMS marketing live under Marketing; Email and SMS settings pages no longer link across groups.
- Names: "Live chat" (inbox) and "Live chat settings"; "Returns and claims" everywhere; "Activity log" vs "CRM
  history"; the packing page vs "Orders to confirm" (owner picks the name). Sentence case in the menu.
- Ticket back link to Inbox; product editor links to Catalog, not redirect stubs; one `h1` per page.
- Dead code out: `PageIntro`, `SecondaryNav`, `ShipmentTracking`, `useDashboardLayout`, `dashboard-classic-only`
  markup, `utils/dashboard*Links.js`, empty `useProducts.js`, `StatCard` once unused.

### 9. R8-6 Screens batch A: messaging — app only, M
- SMS and Email: kit head, kit inputs for 19 raw selects, switches for the secret/clear checkboxes, kit confirm dialog
  for "Queue SMS/email" instead of "I confirm" boxes, empty vs failed, leave guard on templates.

### 10. R8-7 Screens batch B: order operations — app only, L
- Confirm Orders (raw colours, blue buttons, second `h1`, own tabs and banners, captions; scan, video, booking and
  print logic untouched), Payments (kit tabs, pager on All, text beside the status dot), Shipping and delivery
  (labels on 6 fields, kit selects, product picker instead of typing an ID, confirm dialog), after-sales claims
  (Center and Detail on the kit; empty vs failed).

### 11. R8-8 Screens batch C: customers — app only, M
- Calls and tickets: stat cards out, kit form, 14 labels, kit dialog with focus handling; Contacts slide-over focus.
- Live chat on kit inputs and buttons; Inbox "Load more" → `DashboardPager`.

### 12. R8-9 Screens batch D: home, reports, ERP, content — app only, L
- Home: stat cards replaced by one work-queue strip (To confirm, Ready to ship, Problems, Today's sales as linked
  rows; a failed load shows the error, not zeros). Stock view the same.
- Reports and Customer feedback: one `kit-facts` strip, kit tabs, sentence case, no `text-3xl`.
- Daftra ERP and Built-in ERP: erp-* styles → kit; pager and search on invoices, treasury, stock movements, returns.
- Documents (dialog semantics, focus trap, split `documents.vue`), Pages and Help (change tracking, leave guard),
  Media library RTL alignment.

### Later, each on its own
- SERVER-WRITES-01: browser writes (coupons, banners, links, offer cards, top bar, shipping companies, HR, treasury
  RPCs) move behind `requireAdminRequest` routes that log in the same transaction and check revisions.
- PERF-LOCALE-01: load `uiMessageKeys.json` only for Arabic (about 25 KB gzip off every storefront page).
- Split `useDashboardSettingsPage.js` (2,246 lines) by section as sections are touched.
- DEPLOY-PORT-01: `scripts/publish/contracts.mjs` registry and `scripts/deploy.sh` read a `deployments/<name>/` file.

Market releases (4–6) and screen batches (9–12) touch different files; they can alternate if visible changes are
wanted sooner.

## Files and pieces to reuse

- Kit CSS `app/assets/css/dashboard-kit.css`; components `Pager.vue`, `ConfirmHost.vue` + `useDashboardConfirm.js`,
  `NoticeHost.vue` + `useDashboardNotice.js`, `Switch.vue`, `ChoiceCards.vue`, `OptionCard.vue`, `PageBar.vue`,
  `settings/SaveBar.vue`, `SettingsNav.vue`; `utils/stackTable.js`.
- Latest-request pattern `composables/useProductListing.js`; leave guard `composables/useProductEditor.js:57-65`.
- Store settings `composables/useSiteContent.js`, `server/utils/publicSeo.js` (`readSeoSettings`,
  `readPublicSeoDiscovery`), `components/BrandLogo.vue`, `utils/appearance.js`, `pages/dashboard/setup.vue` and
  `server/utils/quickSetup.js`.
- Money and dates today: `utils/commerce.js` (`formatCommerceCurrency`, `formatCommerceDate`), `utils/accountOrders.js`.
- Server auth `server/utils/adminRequest.js` (`requireAdminRequest`); two-step `utils/staffTwoStep.js`.
- App-repo contracts: `docs/dashboard-dialogs.md`, `dashboard-notices.md`, `dashboard-paging.md`,
  `dashboard-tables.md`, `dashboard-dark-mode.md`, `product-save-safety.md`, `product-editor-safety.md`.

## Verification (each release)

- Typecheck and build (`release-tools/dev/build.sh`); regression set (`release-tools/dev/regression-set.sh`) against
  the live baseline (744 pass / 21 known): no new failures. After R8-2 the reset failures should be gone.
- The tests named in each release, plus browser tests of every touched screen in EN/AR × light/dark × 390/1440.
  Screenshots to the owner before asking for the release.
- Brand and market (3–6): a second-store run on a native database and local build (different name, colour, icon,
  currency such as SAR, country, phone rule, regions) through signup, cart, checkout (COD fixture, no live payment),
  account, Dashboard, an email preview and a bill PDF; refusal test for changing currency after an order; guard tests
  for brand and market literals. This deployment's run must look the same as today.
- Migration releases: rehearse on a native database first, then a reset plan dry run (nothing deleted) per scope.
- Release: `qualify.mjs run first`, `operator.mjs prepare/check/approve/apply/verify ×2`; live checks without
  sign-in (home, `/ar`, `/dashboard/login` 200; admin routes 401); the owner's signed-in check.
- After each release: roadmap, both handoffs and the session handoff updated together.
