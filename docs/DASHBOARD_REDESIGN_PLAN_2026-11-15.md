# Dashboard redesign plan, part 2 (DASH-R7) — 15 November 2026

The owner asked for a complete redesign of the Dashboard: look, UX, logic and missing features.
This plan checks what the first plan ([DASHBOARD_REFRESH_PLAN_2026-11-09.md](DASHBOARD_REFRESH_PLAN_2026-11-09.md))
delivered, lists what is left, and proposes the next releases. Each release needs the owner's OK.

Live now: release94 `027dabd7f5fad28c`, commit `3108195`, schema 163 (E434 left/right rename fixes; E433 one pager; E432 one Dashboard notice; E431 tables on phones; E430 kit confirm dialog and dialog buttons; E429 page heads and cards; E428 staff two-step sign-in; E426 dark mode pass; E425 Arabic server messages; E424 DASH-R7F; E423 customer routes fix; E422 DASH-R7E; E421 DASH-R7D; E420 Products > Bundles; E417 the one-page product editor, DASH-R7C). DASH-R7B (Settings pages) is live as E411. The owner put sign-in switches, email templates and order cancellation (E412 entry) before DASH-R7C. DASH-R7A (Payments and alerts, option A) is live as E408;
"Check with Paymob" waits for a legacy Paymob API key on the server.

## 1. What is done (live)

| Area | Release |
|---|---|
| Truthful screens, permissions, safe Settings saves | DASH-R1, R2 (E364–E368) |
| Menu by job (Home, Orders, Products, Customers, Marketing, Store content, ERP, Documents, Settings); Classic layout retired | DASH-R3 (E370) |
| Shared kit: option cards, switches, panels, one corner scale | DASH-R4 (E372–E376) |
| Home, order panel, product editor tabs, Duplicate, Settings split | DASH-R5 (E377) |
| Orders, Products list, Customers, CRM, Support, Live chat, Catalog, Reports, Email/SMS | DASH-R6 (E378–E389) |
| Daftra and built-in ERP pages, Documents, Pages, Help, Store content sections, Coupons | DASH-R6 (E390–E395) |
| Import / Export, Meta tracking, Serialized items and Scan item | DASH-R6 (E400–E402) |
| Confirm Orders rebuilt (one screen, Check per item, Finish books PDC) | E358 |
| Reports status filter and rings, Home month ring, 24-hour feedback | E405 |
| Menu redesign (group opens its first page), Settings menu on every Settings page, seamless page changes, Quick Setup rebuilt | E406, E407 |
| Payments rebuilt around open cases, alerts bell (DASH-R7A) | E408 |
| Settings pages on the kit, one save bar per page, logo checkerboard (DASH-R7B, DASH-LOGO-01) | E411 |
| Product editor and Add product on one page, Scan item unit on the kit (DASH-R7C) | E417 |
| Products > Bundles: bundles, suggestions, automatic bundles, bundle discount (PRODUCT-SETS-01) | E420 |
| Order History, orders export, customer delete check, Returns and claims on the kit (DASH-R7D) | E421 |

## 2. What is not done

### 2.1 Screens still in the old style (large shadow cards, 24 px titles, captions)

- **Settings pages:** done in E411 (DASH-R7B). Was: Store details (long, uneven two-column grid, white logo shows white on white), Payment methods,
  Order flow, Bill design, After-sales policies, Shipping and delivery, Live Chat settings, Team (admin users),
  ERP connection, Activity log, Reset system.
- **Payments page and Payment monitoring** (see section 4).
- **Product editor** and **Add product**: done in E417 (DASH-R7C). Was: about 7,900 px tall, many save buttons.
- **Returns and claims** (Returns tab and the after-sales Center, Detail and Communication settings).
- **CRM Calls and tickets** tab. (**Scan item** details: done in E417.)
- **Dashboard login** page.

### 2.2 Logic and UX problems found

| ID | Problem | Effect |
|---|---|---|
| DASH-PAYMON-01 | The payment monitor shows 8 warnings (6 terminal, 1 overdue, 1 checkout) that never clear | A real payment problem looks the same as old noise |
| DASH-CUST-DEL-01 | Deleting a customer with orders or wallet entries shows a raw database error | Confusing error, no guidance |
| DASH-DIRECT-SERIAL-01 | Edit orders Confirm skips item scanning, so serialized units are not linked to the order | Warranty lookup by label misses those orders (only when serialized items are used) |
| DASH-LOGO-01 | Store details previews a white logo on white (fixed in E411: checkerboard previews) | The logo looks missing |
| DASH-ERRORS-01 | Some admin endpoints still return raw database text; Arabic falls back to "Request failed" | Unclear errors |
| DASH-DARK-01 | Dark mode remaps Tailwind grey, slate and blue scales globally | Odd contrast on old screens |
| RESET-COVERAGE-01 | System reset refuses new tables it does not know (test `quick-setup-progress` fails the same way live) | Reset blocked |

### 2.3 Missing features

| ID | Feature |
|---|---|
| DASH-ALERTS-01 | Done: payments, order problems, Daftra jobs and tickets (E408), courier bookings (E419) |
| DASH-SEARCH-01 | Global search in the top bar: orders, customers, products |
| DASH-CUSTOMER-01 | One customer page: orders, wallet, tickets, chats, notes |
| DASH-TIMELINE-01 | Order timeline: status changes, SMS and emails sent, courier events, staff actions |
| DASH-CARTS-01 | Abandoned carts list (the rate exists; the list does not) |
| DASH-EXPORT-01 | Orders export (CSV) with the same filters as the list |
| PREORDER-CARD-01-REMIND | Reminders to pay the rest of a pre-order deposit |
| PROD-06 | Products grid or list view |
| DOC-01 | Documents storage usage |
| DASH-CONTENT-IMG-01 | Images in Pages and Help articles |
| DASH-INBOX-01 | One support inbox (CRM tickets merged with support tickets) |

## 3. Releases (proposed order)

Each release is app only unless it says otherwise. Each keeps EN/AR, RTL, light/dark/system and phone width.

1. **DASH-R7A Payments and alerts.** Payment monitoring rebuilt as a work list with actions (section 4), the
   alerts center (DASH-ALERTS-01). One migration for "reviewed" records.
2. **DASH-R7B Settings pages.** The eleven Settings pages in 2.1 on the kit: one column per job, save row,
   no captions; Store details split into Store, Logo and colors, Stock; logo previews on a checkered background.
3. **DASH-R7C Product editor.** One page with a sticky section list, one save row, Add product on the same
   layout; Scan item and Serialized details on the kit.
4. **DASH-R7D Orders follow-ups.** Order timeline (DASH-TIMELINE-01), Returns and claims on the kit, orders export,
   friendly refusal for customer delete (DASH-CUST-DEL-01), optional scan of serialized items in Edit orders.
5. **DASH-R7E Customers.** One customer page (DASH-CUSTOMER-01), one support inbox (DASH-INBOX-01), abandoned carts.
6. **DASH-R7F Search and polish.** Global search, products grid/list, Documents storage, images in Pages and Help,
   login page, plain error messages (DASH-ERRORS-01), dark-mode cleanup (DASH-DARK-01).

## 4. Payment monitoring: ideas

**Today.** A chip on every page says "Needs review 8" and links to Orders. The panel on Orders and Payments
lists codes such as "Terminal payment unverified" with no amount, customer, age or action. Nothing can be marked
as reviewed, so the count never falls. Payments also mixes the attempts table, three stat cards, the methods list
and the retry switch on one page.

**Proposal.**
- **Place:** Orders > Payments keeps one page with three tabs: *Needs attention*, *All payments*, *Methods and rules*
  (methods list, retry switch, link to Payment methods settings).
- **Needs attention:** one row per case in plain words, for example "Card payment started, Paymob never confirmed",
  with amount, method, customer, order link and age. Actions:
  - *Check with Paymob* — the existing read-only inquiry; it settles the case when Paymob answers.
  - *Mark reviewed* — with a short reason (customer left, test, duplicate); recorded with the staff name; the case
    leaves the count. Reopens if new evidence arrives.
  - *Open order*.
- **Severity:** Critical only when money may be taken without an order, or an order may be paid twice. A checkout the
  customer left becomes "Abandoned" after 24 hours, not a warning.
- **Top bar:** the chip becomes part of the alerts center (DASH-ALERTS-01) and shows only open cases; nothing shows
  when all is clear.
- **All payments:** the attempts table with filters (method, state, date) and search by order number.
- **Health line:** "Last check 2 min ago" as small text on the page, not a headline.

**Owner choices.**
- A) The proposal above (one migration for reviewed records).
- B) Lighter: keep the page, add plain words, amounts, ages and *Mark reviewed*; no alerts center yet.

## 5. Checks done on 15 November

**Edit orders Confirm compared with Confirm Orders (packing).**
- Same: the order becomes Ready to deliver with the packed time; the same database triggers run (Daftra export on
  every status change; customer SMS rules are placed, paid, processing and cancelled, so neither path sends an SMS
  at Ready to deliver); PDC is booked through the same staff booking code, so the courier SMS and label follow the
  same way; the bill PDF and its one-time email come from the Daftra sync, which both paths start (Confirm Orders
  shows the bill in the courier panel, Edit orders in its Bill panel, which can also email it again).
- Different on purpose: no item scanning, no packing video and no optional customer message; the parcel weight
  comes from Order flow instead of the packer's entry.
- Gap: serialized units are not marked sold or linked to the order (DASH-DIRECT-SERIAL-01).

**Daftra's own PDF bill (DAFTRA-PDF-01).** Read-only recheck on the server, one existing invoice:
- `invoice_pdf_url` (`/invoices/view/{id}.pdf?hash=`) redirects to Daftra's client portal page, with or without the
  API key.
- `/api2/invoices/{id}.pdf` redirects to an error page; `/api2/invoices/{id}/pdf` is 404.
- `/v2/api/entity/invoice/{id}/pdf` returns JSON: invoice data plus Daftra's layout as HTML templates, not a file.
- Conclusion: Daftra does not hand its PDF to the API, so the website cannot attach Daftra's file. Options: keep the
  website's bill (now); or render Daftra's own layout HTML into a PDF on the server (needs a headless browser on the
  VPS); or send customers to Daftra's client portal (needs a Daftra login).
- Evidence (no secrets, no invoice content): `daftra-pdf-recheck-20261115/` outside the repo.

## 6. DASH-R7C Product editor: plan (21 November)

Branch `dash-r7c-editor` from `product-modern` `a198ba6`, worktree `../work-dash-r7c`. App only: no API,
database or save-contract change. Files: `products/edit/[id].vue`, `products/add.vue`, the editor parts
(selling status, warranty, options, SEO, specifications, presentation, family) and the scanned unit in Scan item.

**Layout.**
- Header panel: main image, title, Draft or Published, SKU, price; Back, Duplicate, View in store.
- Section list: sticky beside the page from 1024 px (like the Settings menu), a scrolling row under the top
  bar on phones. It marks the section in view, a dot for unsaved input and a red dot for an error.
  `?section=` opens a section; the old `?tab=` keys still work.
- Product details block, one form and one save row: Details, Price and stock, Options (options and selling
  status), Warranty, Visibility (Draft or Published cards), Search engines.
- Save row: kept at the bottom of the screen while the product details block is in view. Status, Check save
  and Reload when needed, Save changes. Other sections with unsaved input show as links.
- Separate saves: Gallery, Specifications and Presentation as kit panels, each with its own status and save.
- Delete product in a danger panel at the end (or the item-history note).
- Add product: same header, list and block; Create draft. Gallery, Specifications and Presentation open
  after the draft exists.
- Selling status, pre-order payment and warranty become option cards.
- Scan item: the scanned unit, order, buyer, return form and history on kit panels.

**Kept (product safety docs).** Same requests and payloads. One product details save (atomic RPC, revision,
UUID receipt, conflict, Check save, Reload). Gallery, Specifications and Presentation keep their own saves,
row checks and states; nothing claims an all-sections save. Every section stays mounted, so input survives.
Leave guard, unload warning and prerequisite draft retention unchanged. Draft-first creation and required
fields unchanged. Daftra read-only lines, viewer read-only. EN/AR, RTL, light/dark/system, 390 px.

**Checks.** Rewrite `dashboard-product-editor-browser` for one page (input kept, one save with every main
field, an error scrolls to and focuses its field, section links and dots, deep links, leave guard, Duplicate;
EN/AR × light/dark × 390/1440), add an Add product check, update the source tests. Screenshots before release.

**Done 21 November as E417.** Live as release77 `655cb98159cf8328` (commit `4e21295`, app only, schema 156). Added
the section list (`EditorNav`), header (`EditorHead`), section wrapper (`EditorSection`), `useProductEditorSections`
and `utils/productEditorSections.js`; Selling is its own section; Add has no Visibility section (always Draft).
`docs/product-editor-safety.md` (app repo) describes the one page. Checks: typecheck and build,
`dashboard-product-editor-browser` 25/25 (rewritten), `dashboard-items-browser` 22/22 (scanned unit added), source
tests with only the known `ui-localization` failure. The old Codex-era `scripts/*-browser.mjs` harnesses (not in the
suite) still expect the DASH-R5 markup in places. Next: DASH-R7D.

## 7. Screen ledger (21 November, after E420)

Check this before changing a screen. Source: the code on `35fd2f7` and git history. Every commit from 7 Nov 2026 on
carries Claude's co-author line; earlier commits are older work. "Kit" means the compact DASH-R4/R7 classes
(`kit-panel`, option cards, switches, save rows). Redo nothing in A or B; B gets only small, named enhancements.

**A. Current design (Claude, kit) — leave as is**

| Area | Screens | Release |
|---|---|---|
| Products | Product editor and Add product (one page), Bundles, Scan item, Serialized items | E417, E420, DASH-R6 |
| Settings | Store details, Payment methods, Order flow, Bill design, After-sales policies, Shipping and delivery, Live Chat settings, Team, ERP connection, Activity log, Reset system, Quick Setup | DASH-R7B (E411), E406 |
| Store content | Header and footer links, hero banners, offer cards, Hot offers, top bar, SEO, tracking, homepage reviews, product and checkout page styles | DASH-R6 |
| Marketing | Meta tracking, Coupons | DASH-R6 |
| Orders | Payments (open cases), alerts bell | E408, E419 |
| Email | Email > Templates | E413 |
| Menu | Side menu, Settings menu, store name | E406, E407 |

**B. Redesigned by Claude before the kit (DASH-R5/R6, 8–15 Nov) — works; enhance only if asked**

Home; Orders list and the order panel (extended through E420); Confirm Orders (rebuilt 8 Nov); Products list;
Categories, Brands and Reviews; Live chat; Support tickets; CRM contacts; Reports and Customer feedback; Email and SMS
pages; Documents; Pages and Help; Customers and Team lists; Employees; ERP / Daftra pages; Treasury, Procurement,
Sales, Warehouses; Media library; Import / Export. These still use the older page header (`DashboardPageIntro`) and
Tailwind grey/slate colours, so they look a little apart from group A. A header and colour pass is an enhancement.

**C. Not redesigned yet — the remaining UI work**

| Screen | Files | State |
|---|---|---|
| Returns and claims | Done in E421 (staff side). Still old on the customer account: `ClaimForm`, `EvidencePicker` | Customer side only |
| CRM Calls and tickets | `crm/ActivitiesTab.vue` (tiles only in R6), `ActivityDialog`, `ContactPicker`, `Pagination` | Dialog, picker and paging never touched |
| Dashboard login | `pages/dashboard/login.vue` | Never touched |
| Small pieces | `PageIntro`, `products/ListFilter`, `FileDetailsPanel`, `FileViewToggle`, `ShipmentTracking`, `ShippingLabelPreview`, `OrderCodCash`, `catalog/BrandPageEditor` | Never touched |

**Logic still open (checked in code 21 Nov):** DASH-CUST-DEL-01 (customer delete still returns database text);
DASH-ERRORS-01 (24 places in 9 route files return raw database messages, most in `customer-users`); DASH-DIRECT-SERIAL-01;
DASH-DARK-01; RESET-COVERAGE-01 (now also the bundle tables); DAFTRA-PDF-01; "Check with Paymob" waits for a legacy
Paymob API key on the server.

**Features still missing (checked in code 21 Nov):** global search, one customer page, order timeline, abandoned carts
list, orders CSV export, preorder balance reminders, products grid view, Documents storage use, images in Pages and
Help, one support inbox. DASH-ALERTS-01 is done.

## 8. DASH-R7D Orders follow-ups: plan (21 November)

Branch `dash-r7d-orders` from `product-modern` `35fd2f7`, worktree `../work-dash-r7d`. One migration (schema 161, the
status record). Owner choices 21 Nov: record status changes from the release on; a new "Export orders" permission;
refuse deleting a customer with history and offer Disable; defer the serial scan (DASH-DIRECT-SERIAL-01: 0 tracked
units live). Live facts (read-only 21 Nov): 0 claims, 0 returns, 0 tracked units, 29 orders; 3,179 activity log rows,
staff status changes logged as `orders.status.update` / `orders.status.direct`.

**1. Returns and claims on the kit (DASH-R7D-RC).**
- Orders > Returns and claims, Dashboard side only. The claim components are shared with the customer account
  (`staff` prop): the account pages keep their current look; staff mode gets kit classes.
- Returns tab: kit list (order, item, quantity, reason, refund, state, date) with one search and state tabs; the
  "Record return" form in a kit panel with option cards for reason and refund method. Same requests and payloads.
- Claims list: status tabs with counts, one search, kit rows (reference, type, customer, item, status, age).
- Claim page: header (reference, type, status pill, age); main column Purchase, Evidence, Return shipping,
  Messages, History; side column Customer, Decision, Staff actions (actions as option cards, one text field, one
  save), Policy at purchase. Revision conflicts reload as today.
- Claims communication settings on the kit save row.

**2. Order timeline (DASH-TIMELINE-01).**
- Migration `public.order_status_events` (order, from, to, time, source: staff / customer / payment / courier /
  system, staff id when known), written by a trigger on every status change from the release on. Service-only read;
  no RLS policy for browsers. Nothing is backfilled.
- `GET /api/admin-orders/:id/timeline` (Orders permission) merges what exists: placed, payment attempts and paid,
  status events, staff log entries (`orders.*` with this order), packing start/finish and video, courier booking,
  AWB, recovery and tracking states, SMS and emails (type and state only, never text or recipient), Daftra jobs,
  wallet entries, bill re-sends, returns and claims. Each row: time, kind, short label, staff name when staff did it.
- Order panel: a History section with filter chips (All, Status, Payments, Courier, Messages, Daftra, Staff),
  newest first, 50 rows then "Show older". Older orders show what their records hold; a note says status history
  starts on the release date.

**3. Orders export (DASH-EXPORT-01).**
- "Export" on Orders opens a small panel: Orders (one row each) or Items (one row per product line), using the
  current search, dates and queue. Up to 5,000 orders; above that, narrow the dates.
- Permission `dashboard.orders.export` (label "Export orders"), owner by role; added to Team permissions.
- CSV in UTF-8 with BOM (Arabic opens in Excel), cells starting with = + - @ are prefixed so spreadsheets do not run
  them. Columns: order number, date, status, payment method and state, customer name, phone, email, governorate,
  city, items, subtotal, discount, bundle discount, wallet, delivery, fee, total, AWB. Items adds product, SKU,
  option, quantity, unit price. No payment or Paymob references.
- Each export writes `orders.export` to the activity log (filters and row count, no customer data).

**4. Customer delete (DASH-CUST-DEL-01) and plain errors for customer and Team routes (part of DASH-ERRORS-01).**
- Before deleting, the server counts orders, wallet entries, claims and tickets. With any history it refuses:
  "This customer has orders. Disable the account instead." and the dialog offers Disable. Customers with no
  history are deleted as today.
- The 15 places in `customer-users` and `admin-users` routes that return database text return short messages
  (EN/AR) and log the code only.

**Kept.** Order, packing, courier, Daftra, payment and wallet logic untouched; RBAC/RLS unchanged except the new
named permission; customer account claim pages unchanged; EN/AR, RTL, light/dark/system, 390 px.

**Checks.** Native: status events (trigger, sources, no backfill, no browser read), timeline sources and permission,
export (filters, cap, BOM, formula guard, permission, log), customer delete refusal. Browser: Returns, claims list and
claim page in staff mode; order History; Export panel; delete refusal; EN/AR × light/dark × 390/1440. Regression set
as for E420. Screenshots before asking to release. Release: `make-release80.py` pattern (one migration, 160 -> 161).

**Deferred:** DASH-DIRECT-SERIAL-01 (serial scan in Edit orders) until item tracking is used.

**Done 21 November as E421.** Live as release81 `5f5dd7fd92b64836` (commit `017ffd4`, schema 161). Built as planned
except: the claims list filters by status and type in one row (no per-status counts; the API has none); the claim
page puts Staff actions first in the side column. Checks: `order-history-native` 4/4, `order-history-routes-native`
3/3, `dashboard-r7d` 3/3, `dashboard-r7d-browser` 32/32, `dashboard-returns-browser` 10/10 (caught a phone-width
overflow, fixed); regression set equal to the live baseline. Contract: `docs/order-history.md` (app repo).

## 9. DASH-R7E Customers: plan and build (22 November)

Branch `dash-r7e-customers` from `product-modern` `017ffd4`, worktree `../work-dash-r7e`. One migration (schema 162).
Owner request 22 Nov: start DASH-R7E and list customers by most visits, most orders, most wallet money "and like
that"; no AI captions. Owner choices: build with the migration; abandoned carts as a list with contact links (nothing
sent); one inbox for support tickets, live chats, CRM cases and return claims. Live facts (read-only 22 Nov): 556
customers, 35 with signed-in visits (208 of 16,991 sessions), 20 buyers, 13 wallets, 19 carts with items, 5 open
tickets, 0 chats, 0 CRM cases, 0 claims. The ranking query runs in 3 ms on live data.

- **Customers** (`/dashboard/customers`): kit list with sort chips (Newest, Most orders, Most spent, Most visits, Wallet
  balance, Last visit, Cart value), filter chips (All, Bought before, Wallet money, Items in cart, Disabled), one
  search (name, email or phone), columns on desktop and the sorted number first on phones. Sort, filter, search and
  page stay in the address. One plain line under the chips only for Visits (signed in only) and Spent (delivered and
  completed). Moved out of Team; the old address redirects.
- **Customer page** (`/dashboard/customers/:id`, DASH-CUSTOMER-01): header with Call, WhatsApp and Email; facts
  (orders, spent, visits, wallet, accepted); Orders (opens the order panel; All orders opens Orders searched by email);
  Cart; Support (tickets, chats, claims, by permission); Viewed products; Contact; Wallet (now a kit panel); staff
  Notes (Customers manage writes; log keeps ids only); Account (Disable, Delete with the R7D refusal).
- **Abandoned carts** (`/dashboard/carts`, DASH-CARTS-01): signed-in carts unchanged over 1 hour, 1 day or 7 days, with
  value, items, last change, last order and contact links.
- **Inbox** (`/dashboard/inbox`, DASH-INBOX-01): Open/Closed, source chips with open counts, Assigned to me, search;
  rows open the ticket, chat, CRM case (`?activity=`) or claim. Replaces the *Support tickets* menu entry; the tickets
  alert opens it.
- Contract: `docs/customers.md` (app repo). Release tooling: `release-tools/make-release82.py`, `build-release82.sh`.

**Checks.** `customers-r7e-native` 7/7, `customers-r7e-routes-native` 5/5, `dashboard-customers-browser` 34/34
(rewritten for the new pages; EN/AR × light/dark × 390/1440 plus view-only staff), typecheck and build. Regression set
(37 files) fails only the live commit's known cases; `dashboard-payments-browser` needed the new tickets alert link
(10/10 after the update).

**Done 22 November as E422.** Live as release82 `6b9360355b9e4ad6` (commit `98a6b87`, schema 162); both verifies passed
(10:09 UTC). Found live: the Caddy customer rule passes only `GET /api/customer-users` and `/api/customer-users/:id`, so
the customer page reads, notes, carts and customer Disable/Delete answer 403 (Disable/Delete always did). Fix `e0c0e45`
moves them to `/api/admin-customers/*`; ready as E423 (app only) for the owner's OK. Next: DASH-R7F.

**E423, 22 November.** The fix is live as release83 `b43be739c852327a` (commit `e0c0e45`, app only); both verifies
passed (14:49 UTC) and the new routes reach the app. Next: DASH-R7F.

## 10. DASH-R7F Search and polish: done 22 November as E424

Owner: "Go Ahead for the next. build then deploy". App only (schema 162), release84 `9f7e12ee215d739b`, commit `1ded966`; both verifies
passed (15:56 UTC) and the new routes reach the app.

| ID | Done |
|---|---|
| DASH-SEARCH-01 | Top-bar search: orders, customers, products (five each, per permission); `/` or Ctrl+K; overlay on phones |
| PROD-06 | Products List/Grid switch, kept per browser |
| DOC-01 | Documents storage used by kind (totals only; Upload and manage documents) |
| DASH-CONTENT-IMG-01 | Add image in Pages and Help; only `/uploads/` images render; `help_articles` upload section |
| Login | `/dashboard/login` stands alone on the kit; sign-in logic unchanged |
| DASH-ERRORS-01 | No database text in the remaining routes; Arabic for new and 57 common messages |

DASH-DARK-01 (screen-by-screen dark pass) was done as E426 (section 12). Contract: `docs/dashboard-r7f.md` (app repo).

## 11. DASH-ERRORS-AR-01 Arabic server messages: done 22 November as E425

Owner: "Arabic messages", then "Commit and build". App only (schema 162), release85 `434edfa36c1de012`, commit
`5d9aa17`; both verifies passed (22:41 UTC). 1,253 server and database messages now have Arabic: 1,227 exact
texts and 26 with values. `tests/server-messages-arabic.test.mjs` fails when a new message has no Arabic.
Contract: `docs/server-messages-arabic.md` (app repo).

## 12. DASH-DARK-01 dark mode pass: done 23 November as E426

Owner: "Start dark mode pass", then "Commit and build". App only (schema 162), release86 `484fd6c53908d99d`, commit
`20ccafc`; both verifies passed (08:05 UTC). 81 screens checked in dark mode. Warning text uses `--warning`;
Dashboard-only dark shades cover pills, text and borders; SMS marketing and shipping tariffs use the theme tokens.
`tests/dashboard-dark-coverage.test.mjs` fails when a Dashboard colour has no dark value. Contract:
`docs/dashboard-dark-mode.md` (app repo).

Left from this plan, after the 23 Nov review (each needs the owner's choice): DASH-R7G (old page header on 13 pages,
old cards, group C screens), DASH-CONFIRM-01, DASH-BUTTON-01, DASH-NOTICE-01, DASH-TABLES-01, DASH-PAGING-01,
AUTH-BRAND-01 and STAFF-LOGIN-01. Details in the roadmap's E426 entry.

## 13. STAFF-LOGIN-01 two-step sign-in: live 23 November as E428

Owner: "Staff two-step sign-in", with enforcement in the Dashboard, the server and the database, and an owner switch.
One migration (schema 163), release88 `3b8cdd9557903edc`, commit `773b9cd`; both verifies passed (10:39 UTC). E427
stopped before any change. Screens: code and setup steps on the staff login, Sign-in security, Team switch and reset.
Contract: `docs/staff-two-step.md` (app repo). Left from STAFF-LOGIN-01: an own staff login address and branding.

## 14. DASH-R7G page heads and cards: live 23 November as E429

Owner: "Page headers first", then "Commit and build". App only (schema 163), release89 `f087508c80248dfe`, commit `76eedf8`;
both verifies passed (18:17 UTC). The old page intro and section tabs drew nothing in the Dashboard layout. The
group B list pages now start with a kit panel head (title, count, tabs, search, main action). Older cards became kit
panels. Contract: `docs/dashboard-r7g.md` (app repo). Group B in the ledger now matches group A's look. Left:
DASH-BUTTON-01 (dialogs and pickers), DASH-CONFIRM-01, DASH-NOTICE-01, DASH-TABLES-01, DASH-PAGING-01, the group C
dialogs and AUTH-BRAND-01.

## 15. DASH-CONFIRM-01 and DASH-BUTTON-01: live 23 November as E430

Owner: "Dialog buttons and confirms", then "Commit and build". App only (schema 163), release90 `539bd51ba36f9631`, commit
`9c22988`; both verifies passed (21:36 UTC). All 44 browser confirm boxes use one kit dialog
(`DashboardConfirmHost`, `askDashboardConfirm`). Dialog buttons use the kit primary; the camera station keeps its
blue. Contract: `docs/dashboard-dialogs.md` (app repo). Left: DASH-NOTICE-01, DASH-TABLES-01, DASH-PAGING-01 and
AUTH-BRAND-01.

## 16. DASH-TABLES-01 tables on phones: live 24 November as E431

Owner: "Start Tables on phones, Once finish, deploy them". App only (schema 163), release91 `d37d6cd38d4d85ef`, commit
`03e97ed`; both verifies passed (09:29 UTC). Nine wide tables show one card per row up to 640 px
(`kit-table-stack`, `v-stack-table`). Contract: `docs/dashboard-tables.md` (app repo). Left: DASH-NOTICE-01,
DASH-PAGING-01 and AUTH-BRAND-01.

## 17. DASH-NOTICE-01 one notice for finished actions: live 26 November as E432

Owner: "Saved message", then "Commit and build". App only (schema 163), release92 `77c07ab00ac1f353`, commit `7b487f6`; both
verifies passed (08:45:23 UTC). Saves and sends on 15 screens show one short notice (`notifyDashboard`,
`DashboardNoticeHost`); errors and save bars stay in place. Contract: `docs/dashboard-notices.md` (app repo). Left:
DASH-PAGING-01 and AUTH-BRAND-01.

## 18. DASH-PAGING-01 one pager for Dashboard lists: live 26 November as E433

Owner: "Start Paging, once you finish it then build & deploy". App only (schema 163), release93 `bf9f4b4e56305c39`, commit
`60ecbd2`; both verifies passed (09:41:58 UTC). Every Dashboard list (24 pagers) uses `DashboardPager`; the
broken CRM pager is gone. Contract: `docs/dashboard-paging.md` (app repo). Left: AUTH-BRAND-01.

## 19. Next: the DASH-R8 plan (28 November)

The owner asked for a stable Dashboard with no AI captions that works under any brand and market. The plan is in
[DASHBOARD_R8_PLAN_2026-11-28.md](DASHBOARD_R8_PLAN_2026-11-28.md): R8-1 stability, R8-2 reset coverage and store time
zone, R8-3 brand, MARKET-01a–c, R8-4 copy, R8-5 navigation, R8-6 to R8-9 screens. AUTH-BRAND-01 is part of R8-3 and
RESET-COVERAGE-01 part of R8-2. R8-1 (stability fixes) is live as E435, release95 `b42d7541092c146b` (28 Nov). R8-2 (reset coverage, store time zone) is
live as E436, release96 `8f14bd3d9d2a7fcc` (29 Nov). R8-3 (store brand) is live as E437, release97
`810f8f51438f3b0c` (29 Nov).
