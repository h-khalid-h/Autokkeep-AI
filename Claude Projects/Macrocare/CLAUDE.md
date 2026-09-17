# Macrocare — project working notes (Claude Code)

Working directory: `/Users/hkhalid/Claude Projects/Macrocare`. The Next.js app lives in
the **`macrocare-next/`** subfolder (a clone of `github.com/MacrocareAI/macrocare-next`).
The deliverable docs (`Macrocare-*.md`, `Country-Aware-*.md`) live here in the parent folder.

## Repo & branches
- Remote `origin` → `MacrocareAI/macrocare-next`. `gh` is authed as `h-khalid-h`.
- **`main` AUTO-DEPLOYS to production** via self-hosted EasyPanel (`host.datac.com/projects/macrocare`)
  on every push. There is **no CI or staging gate**. Never push to `main` without explicit
  confirmation; run `npm run build` locally first.
- **`country-aware` and `feature/top-treatments-all-in` are FULLY MERGED into `main`**
  (verified 2026-08-27: both 0 ahead / ~300 behind, no open PRs). Branch off `main` for new
  work; the "country-aware is the next production line" note above this date is history.

## Commands
- Dev server: `npm --prefix macrocare-next run dev` (or `preview_start` name **macrocare-next**, port 3000).
- Build: `npm --prefix macrocare-next run build`.
- Tests: `npm --prefix macrocare-next test`.
- **Smoke (the real gate): `cd macrocare-next && SMOKE_START=1 node scripts/smoke.mjs`** after a
  build. Boots the built server and asserts no route returns 5xx. A build and a green test suite
  both pass on a render-time `ReferenceError` — that shipped once and 500'd every page. Run this
  before any push that touches a layout, a page, or anything they import.
  **A 404 fixture does not exercise a page's render path** — the deal detail page 500'd on
  production for two days while smoke stayed green, because its only deal URL was a draft slug
  that hit `notFound()` before the body rendered. Every dynamic page type in the smoke list
  needs at least one slug that actually renders a 200.
- Lint: `npm --prefix macrocare-next run lint`.
- **A Directus edit now reaches visitors in seconds — LIVE since 2026-08-17.** Fetchers still
  cache for 1–6h (`revalidate: 3600`–`21600`), but the cache is now invalidated on demand
  instead of waiting out the TTL or forcing a full redeploy to fix one row.
  - `POST /api/revalidate`, header `x-revalidate-secret`, body `{paths[], tags[]}`. A path may
    be a string, or `{path, type}` where type is `'page' | 'layout'`.
  - `REVALIDATE_SECRET` is set on the EasyPanel service `macrocare-frontend / macrocare_production`.
  - Directus Flow **`[Cache] Revalidate site after content change`** (id
    `c70fba51-6e86-4fd7-9d06-a94c1d78e1a8`, active) fires on create/update/delete across **23**
    collections and POSTs one subtree call: `{"paths":[{"path":"/[locale]","type":"layout"}]}`.
    **`addresses` and `addresses_translations` were added 2026-09-14** (with Hassan's go-ahead):
    an address edit changes the partner page, the place pages and the breadcrumbs, and the Flow
    already watched districts and governorates — the address row was the one hop it missed, so
    the Jeddah correction sat behind the fetch TTL. `address-fixes/flow-options-before.json`
    holds the 21-collection options for rollback.
  - It watches the **`*_translations` tables as well as their parents** — a translator editing
    Arabic updates `catalog_translations`, never `catalog`, so watching only parents would miss
    every non-English edit.
  - Verified end to end on production: edit a price in Directus, call nothing, and the page
    (visible text *and* JSON-LD) shows the new value in **under 5 seconds**.
  - Deliberately **not** coalesced. A window that skips duplicate calls can drop an edit: if a
    page re-renders between two edits inside the window, the second is skipped and invisible
    until the TTL. Trailing-edge coalescing would be correct but `revalidatePath` needs Next's
    request context and throws from a timer.
  - `curl -s https://macro.care/api/revalidate` reports `{"configured": true|false}` without
    revealing the secret. To rotate: change the EasyPanel env var (which redeploys) and update
    the header value on the Flow's operation — both must match.
  - **Smoke only GETs this route.** A POST handler that threw on every call once shipped green
    (the build compiles a `ReferenceError` fine). `tests/revalidateRoute.test.js` exercises the
    POST path itself — keep it that way.
- **Auto-deploy was never flaky — it was DISCONNECTED, and is now fixed (2026-08-27).** All
  four GitHub push webhooks pointed at PREVIOUS panel servers (209.38.218.19, 34.18.109.122);
  the live panel is 34.18.125.16, so no push ever reached it. The four dead hooks are
  deactivated; hook 671188127 now POSTs to the current service's deploy URL
  `http://34.18.125.16:3000/api/deploy/16c3eaca34ee6aedbc042db457be619a0e6941a27483c5ce`
  (service `macrocare/website` — the OLD f2a32c31… webhook belongs to the retired
  `macrocare-frontend/macrocare_production` service). Still poll `/api/health` after any push;
  during the container swap it briefly returns an EMPTY body — parse defensively.
- **The site is served by EasyPanel service `macrocare/website` since 2026-08-27** (unification:
  one `macrocare` project = website + macrocare[Directus] + macrocare-database + chatwoot stack).
  Domains macro.care + www.macro.care re-pointed atomically via `domains.updateDomain`; the old
  `macrocare-frontend/macrocare_production` service is KEPT RUNNING (reachable at
  macrocare-frontend-macrocare-production.0hqwb7.easypanel.host) as instant rollback — re-point
  the two domain rows back to roll back. Delete it + the `dev` service + the `macrocare-frontend`
  project after a quiet week. Generic-git sources use a PER-SERVICE SSH deploy key: `website`'s
  key is repo deploy key 161515609 ("Easypanel macrocare/website - DO NOT REMOVE").
  `NEXT_PUBLIC_GOOGLE_VERIFICATION` (a literal placeholder that shipped on every page) was
  dropped from the new service's env. EasyPanel tRPC auths with the token in the panel SPA's
  localStorage (`easypanel` key, state.token), not the session cookie.
- **`dashboard.macro.care/robots.txt` now allows `/assets/`** (Directus `ROBOTS_TXT` env, set
  2026-08-27; quoted multiline in the EasyPanel env blob parses correctly) — Google can fetch
  CMS images for result thumbnails + Google Images. Admin and items API stay disallowed.
  Cloudflare caches robots.txt for 4h (cf-cache-status HIT), so verify origin changes with a
  cache-busting query string.
- **Deploy verification: `curl -s https://macro.care/api/health`** returns `{commit, builtAt}`
  stamped at build time (`scripts/write-build-info.mjs`). Poll it after triggering a deploy —
  never infer freshness from chunk hashes or `Last-Modified` (content-hashed chunks are
  byte-identical across server-only changes, and the build cache preserves mtimes).

## Stack
Next.js 16 App Router, React 19, Tailwind v4 (tokens in `src/app/globals.css` `@theme` — there is
**no** `tailwind.config.js`/`@config`), next-intl. Bilingual **en / ar** (ar is RTL). Fonts via
`next/font` (Inter, Plus Jakarta Sans, Rubik). Routes under `src/app/[locale]/`.

## Backend (Directus)
`https://dashboard.macro.care` — the single backend for the site, the Macrocare App, and Healsy.
Query it with the admin token (provided by Hassan; **do not hardcode it in committed files**) via
curl, e.g. `curl -sg -H "Authorization: Bearer $TOKEN" "https://dashboard.macro.care/items/<collection>?..."`.
Key collections: `catalog` (treatments), `categories`, `specialties`, `partners`, `governorates`
(destinations), `blogs`, `seo`/`pages_seo`, `channels`, plus PII collections (`inbox`, `bookings`,
`medical_records`, `directus_users`). Public content is bilingual via `*_translations`
(languages_code `en-US` / `ar-SA`). Prices live on `partners_catalog.price`.

## Conventions (hard rules)
- **`dashboard.macro.care/robots.txt` is `Disallow: /` — Google may not fetch ANY image hosted
  there, so a Directus-hosted og:image can never be a result thumbnail no matter how correct the
  markup.** Share + JSON-LD images therefore go through `publicAssetUrl()` (utils/Seo.js) onto
  `macro.care/media/…`, proxied by a next.config rewrite. Two traps proven on 2026-08-27: the
  intl proxy matcher must exclude `media` BY NAME (asset ids are extensionless UUIDs, so the
  `.*\..*` file escape misses them and the middleware 308s `/media/<uuid>` to a 404); and the
  three facet shapes (9,429 URLs) build metadata by hand — new facet pages must merge
  `shareCardMeta()` or they ship imageless again. DEPLOYED to production 2026-08-27 21:02 (f6b6a23; the push-deploy did not fire, the webhook did) and verified live: facet og:image + /media 200 image/jpeg 1200x630 + JSON-LD images all on macro.care.
- **A scoped token's `/fields/<collection>` listing SILENTLY OMITS alias fields**, which makes a
  permission artifact look like a schema gap. `/fields/catalog` returned 29 fields with no
  `product_details`, `regulatory` or `billing` group, so I concluded those groups did not exist and
  that 10 per-Kind fields were unreachable in the Studio. They exist — ids 1204/1205/1206, with
  chosen icons and correct `Hide for other Kinds` conditions. The role's explicit field allowlist is
  enumerated from DATABASE COLUMNS, and an alias/group field has no column, so it can never appear
  in that list. `POST /fields` then returns 400 "already exists" while the listing still hides it.
  Diagnose with `GET /fields/<collection>/<field>` (200 = real, 403 = absent) and check
  `GET /users/me` — a scoped token returns only `id`. Never read absence from a listing as proof a
  field does not exist.
- **Directus permissions are per-field; one forbidden field rejects the entire query.** A
  `date_updated` denial silently removed 3,096 URLs (every partner page) from the sitemap. If a
  Directus query returns 0 rows, suspect a field before a filter. The site token is scoped to
  published content, not admin.
- **The sitemap is baked at BUILD time and ships EMPTY unless `APP_ENVIRONMENT=production` is set
  during the build.** `src/app/sitemap.js` returns `[]` when `NODE_ENV !== 'production' ||
  APP_ENVIRONMENT === 'development'`, and it is a static metadata route — the value at BUILD time
  is what ships; no runtime env rescues it. A build missing that variable serves an empty
  /sitemap.xml (all ~12.6k URLs invisible to Google) and nothing errors. To see the real sitemap
  locally you must BUILD with it: `env NODE_ENV=production APP_ENVIRONMENT=production npm run
  build`. Setting it only on `next start` serves the empty baked copy — that cost me two
  false "regression" readings.
- **THE MOBILE APP HARDCODES EIGHTEEN DIRECTUS IDS, NOT ONE** (counted 2026-09-10). The bullet
  below said one, and it is the one everybody knew about. The other seventeen are in
  `lib/models/serviceModel.dart` (14 — the home screen's service tiles, including
  `22c46219-392f-4b61-aa8b-ee4e830b2bc3` used for THREE separate tiles),
  `lib/constants.dart` (2 more: `KUserAvatarFolderId`, `KUserMedicalRecordsFolderId` — Directus
  FOLDER ids), `lib/models/createNewOrderModel.dart` (a channel) and `lib/models/relativeModel.dart`
  (a role). Every one fails the same silent way: Directus does not warn that a filter matched
  nothing, so the screen comes up empty for everyone at once, with nothing in any log.
  `npm run gate:app` in corebase (`check-app-anchors.mjs`) reads the ids OUT OF THE DART — never a
  hand-kept list — and asserts each still addresses an entity, channel, folder, role or policy.
  **As of 2026-09-13 it reports 2 of 17 dead, down from 4:** the two upload FOLDER ids (Avatars,
  Medical Records) now exist in the kernel's Directus under production's ids, created and proved
  by `access.mjs` under the withheld folder, so an unchanged app's uploads land somewhere real and
  withheld. The order-channel uuid and the relative-role uuid cannot be carried — the kernel keys
  channels by text and models a role as a `party_role` — and resolve only when the app stops
  pinning them, which is app work with no Flutter toolchain on this machine and a device test
  required.
  Also: **`macroServicesService` calls no API at all.** It declares `endPoint: "api/services"` and
  then overrides `getAll` to return a hardcoded Dart list of seven `ServiceModel` constants. So
  "nothing is hardcoded" describes the TARGET, not the app as it stands.
- **The mobile app hardcodes ONE Directus UUID: `KEmergencyId` = `02ed58f9-3631-4498-aaae-2d49b4a6f0af`
  → the `emergency` CATEGORY** (`MCmobileAPPs/lib/constants.dart`, used as
  `filter[category][_eq]`). Archiving, deleting or re-pointing that category silently empties the
  app's emergency screen — Directus will not warn you. Verified 2026-08-16: intact, 6 items.
  The app filters by CATEGORY and never reads `kind`, so re-kinding is safe for it; moving an item
  OUT of the emergency category is not.
- **`catalog_kinds.is_app_visible` is decorative today** — no client reads it (the app has zero
  references to `kind`, `catalog_kinds` or the flag; re-verified 2026-08-17, `MCmobileAPPs/lib`
  reads `catalog` only in `emergencyTypesService.dart`). Marking a kind app-visible does NOT make
  it appear in the app; that needs app work. Treat the flag as intent, not behaviour.
- **Which `catalog_kinds` flags are load-bearing on the WEBSITE** (2026-08-17): `is_website_visible`
  (gates the item query), `route_prefix` (via `CATALOG_ROUTE_PREFIX`), `has_clinical_content` and
  `has_min_days`. Still decorative: `has_inventory`, `has_regulatory`, `has_billing_interval`,
  `has_provider_listing`, `price_model` — harmless while all three visible Kinds are
  quote+provider-listed, load-bearing the moment medication/device get a route.
- **A catalog item's schema.org `@type` comes from its Kind, and the map lives in CODE**
  (`src/utils/catalogSchemaType.js`), not in Directus — same reasoning as `CATALOG_ROUTE_PREFIX`.
  Adding a Kind already needs a deploy for its route, so a CMS field buys no agility while asking
  an operator to pick a schema.org term, where a typo publishes invalid markup with no UI feedback.
  `scripts/check-catalog-kinds.mjs` (in CI) fails the build on a Kind with no type declared or a
  type outside the allowlist; without it a new Kind falls back to `MedicalProcedure` **silently**.
  Two rules the builders enforce: schema.org defines `offers` on neither `MedicalProcedure` nor
  `MedicalTest`, so a priced clinical item keeps a SEPARATE `Service` node — but a `Service`-typed
  Kind gets ONE node, since its commercial node IS its entity node; and `status` is only defined on
  `MedicalProcedure` and subtypes, so it is not emitted on `MedicalTest`/`Drug`/`MedicalDevice`.
- **Gating a Kind-specific field OFF is not automatically the fix — check what it deletes first.**
  `has_clinical_content=false` on `service` looked like "hide the Symptoms/Diagnosis tabs", but
  three published services hold ~8,000 characters of real prose in those fields because they were
  the only rich-text boxes on offer (air-ambulance 3,581, site-clinic 2,618, yoga-retreats 1,786 —
  the last literally opening "Yoga retreats are not associated with specific medical symptoms").
  The shipped fix MERGES that copy into Overview. Same shape of question for any other flag.
- **CI now gates published DATA, not just code**: `scripts/check-published-data.mjs` fails the
  build if a published catalog item / partner / category / specialty is named like test data. It
  reads the PUBLIC API (no token — a draft named "test" is fine, a published one is not) and SKIPS
  on network failure so a Directus blip cannot block a deploy. Keep its pattern prefix-anchored:
  a first version matched `-test$` and failed on `radiology-test` and `cardiac-stress-test`.
- **`partners_catalog.price` is USD, not EGP.** `BASE_CURRENCY='EGP'` is the DISPLAY base the site
  converts INTO — `usdToBase(price)` in topTreatments/entityTreatments and `priceCurrency: 'USD'`
  in the AggregateOffer schema are the actual contract. I misread BASE_CURRENCY and stamped 2,100
  rows `currency=EGP` before catching it; an EGP figure in that field publishes ~50x the real
  price. See `Macrocare-Price-Review.md` for the contract and the outlier rows awaiting a human.
- **JSON-LD and llms.txt do not render locally.** Both are gated on `!isDev`
  (`NODE_ENV !== 'production' || APP_ENVIRONMENT === 'development'`) and `.env` sets
  APP_ENVIRONMENT=development — so a normal `next build && next start` emits NO structured data
  and 404s /llms.txt by design. To verify either, start the built server with
  `APP_ENVIRONMENT=production`. Do not "fix" the local 404, and never ship schema you have not
  seen render.
- **Uniform ~22s Directus latency means a dead edge IP, not a slow query.**
  `dashboard.macro.care` resolves to two Cloudflare A records; on 2026-08-17
  `188.114.96.6` accepted no TCP connection at all from this machine (40s, no
  connect) while `188.114.97.6` answered in 0.27s. Node picks per-connection, so
  roughly half of all fetches burned ~22.5s in `connect` before falling back —
  enough to blow the 15s fetch timeouts, fail the build's data fetches, and 500
  `/en/destinations` in smoke. Symptom to recognise: `time_total` clustered
  tightly around 22.8s with `time_connect` holding almost all of it, plus the
  occasional 0.3s outlier. Diagnose with
  `curl --resolve dashboard.macro.care:443:<ip>` against each A record; work
  around it with `NODE_OPTIONS=--dns-result-order=ipv6first` (IPv6 was healthy).
  **Do not read a smoke failure as a code regression until this is ruled out** —
  production was serving the same route at 200 throughout.
- **One `NextIntlClientProvider` without a `messages` prop re-inlines the whole locale file
  into EVERY page.** next-intl's server wrapper is literally
  `messages: v === undefined ? await getMessages() : v`, and Next ships the ROOT
  `app/not-found.js` boundary inside the RSC payload of every page, not just 404s. So the
  provider in `not-found.js` was serialising all 31 namespaces sitewide and silently
  cancelling the trim in `[locale]/layout.jsx`. Fixing it cut `/en` from 412,875 to 379,238
  bytes and the flight payload from 202,856 to 169,285 chars.
  `scripts/check-client-messages.mjs` now fails the build on any provider missing the prop.
- **Checking for raw keys and page size does NOT prove a message trim worked.** Both were
  green while the trim was a complete no-op. The only valid test is to compare what is in
  the RSC flight payload (`self.__next_f.push` chunks) against what the page actually
  renders: a message string present in the flight payload but absent from the visible HTML
  was never rendered, so it is there only because a whole messages object was serialised.
  Strings present in both are ordinary page content, not a leak.
- **`{isMounted && <Carousel>}` renders NOTHING on the server.** Splide needs the DOM, so the
  pattern is tempting, but it means the server ships an empty div. Treatment category pages —
  the hub for a whole category — served **zero** `<a href=".../diseases/...">` links:
  `/en/treatments/advanced-diagnostics` returned 200 with 25 items in Directus and 2,165
  chars of text. Crawlers and JS-less clients saw an empty category. Fixed by rendering the
  same cards as a scrollable row server-side and letting Splide take over on hydration
  (0 → 25 links, 2,165 → 9,144 chars). Same fix applied to `AvailableAtSlider`. If you add a
  carousel, render its items server-side first — and check with
  `curl <url> | grep -c 'href="/en/'`, not by looking at the page in a browser, which always
  has JS.
- **A leftover `next start` makes local smoke test the WRONG build, silently.**
  `SMOKE_START=1` spawns a server, but `waitForServer` only asked "is something
  listening?" — so a server left from an earlier run answered and the suite reported 38 green
  routes for a build it had never loaded. One sat on port 3123 for **2h57m** while repeated
  runs "passed". It also made a route change look broken (a field read as null) when the code
  was fine. `smoke.mjs` now refuses to start if the port is already serving. GitHub CI was
  never affected — it runs in a fresh container — so CI, not local smoke, is the gate to
  trust. If a local result contradicts CI, suspect a stale server first:
  `lsof -nP -iTCP:3123 -sTCP:LISTEN`.
- **A 200 is not proof a page worked.** `topTreatments.js` threw a TDZ error on every homepage
  render for days; the caller caught it and degraded to an empty list, so the page returned 200
  and tests, build AND smoke all stayed green while the homepage's main grid was empty in all 9
  locales. Any fetch wrapped in degrade-on-failure can fail silently — gate the CONTENT, not the
  status. `smoke.mjs` supports `{path, expect, mustMatch}` for exactly this; add a mustMatch when
  a page's whole purpose is a list that comes from Directus.
- **A cached MISS is a 404 you cannot undo without a deploy.** `unstable_cache` stores a
  not-found result for the whole revalidate window (partner detail = 6h), so requesting a URL
  before its row exists — or before a slug rename lands — pins a 404 on it. Order is: change
  the data first, request the URL second. If you get it backwards, the only fix is bumping the
  cache key and redeploying.
- **Routing a Kind can turn a live category page into a 404 — check before you flip.**
  Adding `service: 'services'` to `CATALOG_ROUTE_PREFIX` emptied
  `/treatments/medical-assistance-services`, an indexed 200, because that category holds
  six services and NO treatment. `CatalogCategoryPage` now 308s a category whose children
  have all moved to exactly one other prefix — but **only from the default prefix**. A
  first version redirected from every prefix and made all 36 categories resolve under all
  3 prefixes in all 9 locales; smoke caught it via `/en/diagnostics/dental-care` returning
  308 where it must 404. Before routing a new Kind, run the check: which categories would
  be left with no child of the mounted Kind?
- **A category's Kind TAGS do not decide its URL — the items in it do.**
  `medical-assistance-services` is tagged both `treatment` and `service` (the treatment tag
  is what lists it in the mega-menu) while holding only services. `categoryHomePath(locale,
  slug, childKinds)` is the one builder for a category link: it prefers the default prefix
  whenever anything still routes there, so a mixed category keeps its indexed URL. Four
  surfaces had to be fixed to use it — sitemap, mega-menu, /treatments index card,
  /api/search — and each needed `catalog.kind` ADDED to its query first. Selecting a field
  is not the same as returning it, and a sitemap must list destinations, not redirects.
- **Prices: `node scripts/check-price-outliers.mjs` (advisory, also in CI).** Every price
  error so far was found by hand. Two detectors, and the second matters most: **when the
  error is the MAJORITY, the median IS the error** — 49 of 60 consultation offers are
  exactly $1,000 across 48 doctors, so a median/ratio test flags the correct $25–$50
  minority as the outliers. The recurring root cause is a figure typed in EGP into the USD
  `partners_catalog.price` field; dividing by 50 lands it back among its peers. NEVER
  invent a price to fix one — withdraw it (`price: null`) and the page falls back to
  "request a free quotation". Withdrawals so far are logged with their originals for
  one-PATCH rollback; see `Macrocare-Price-Review.md`.
- **Slug casing is fixed in the page, never with a redirect.** Next matches redirect sources
  case-insensitively, so a case-only redirect points at itself and loops (it took a destination
  page down once). `utils/slug.normaliseSlug` lowercases the incoming segment; row slugs are
  stored lowercase; canonical derives from the ROW slug so casings consolidate.
- **Never pass non-ASCII JSON through shell interpolation when writing to Directus** — a
  cutover copy script stripped the backslashes from `م`-style escapes and stored literal
  `u0645…` text in every Arabic mirror row; the /ar deal page shipped that to visitors. Write
  the JSON to a file and `curl -d @file`, or pass it as a python-subprocess argv. After ANY
  bilingual write, verify by reading the row back and checking for the `u0[0-9a-f]{3}` pattern.
- **Never edit JSX with regex or `str.replace` scripts.** Deleting a `const` whose variable was
  still referenced further down — in a different scope — took production down for ~10 minutes.
  Read the file, make the edit, then actually render a page.
- **`fit=cover` on a share image is destructive, and the data decides how badly.** og:image
  forces a 1200x630 box; `cover` centre-crops to fill it, which is harmless on landscape and
  decapitates portraits. Macrocare's images are **233 portrait to 2 landscape** (they are studio
  headshots), so cover cropped essentially every provider — the live card for
  prof-dr-amr-abdel-aal was mouth, chin and lab coat. Now `fit=contain` via a Directus
  `transforms` chain. Two ops, both needed: a top-level `&background=` is **silently ignored**,
  and these are transparent PNGs that flatten to BLACK in JPEG, so `flatten` fills the source's
  own transparency and `resize`'s own `background` paints the letterbox pad. Guarded by
  `tests/ogImage.test.js`. Check orientation before choosing a fit mode, and never ship a
  transform you have not fetched and looked at.
- **THE 2026-08-12 ANALYTICS COLLAPSE WAS NEVER FIXED — it ran for 16 DAYS.** The bullet below
  describes the 2026-08-18 Consent Mode v2 change as the remedy. It was not: measured on the
  property's own New-vs-Returning chart on 2026-08-27, new users ran **250-500/day until 12 Aug,
  then sat at ~0 every single day through 27 Aug**. The line never recovers. Root cause:
  `analytics_storage: 'denied'` by default means every hit is a **cookieless ping** — it creates
  no identified user, produces **NO active user in Realtime**, and feeds only behavioural
  modelling that needs volume/consent-rate thresholds this site does not meet. "GA4 loads under
  Consent Mode" is NOT "GA4 measures anyone". **Fixed 2026-08-28 with region-scoped defaults**
  (`region: [EEA 27 + IS/LI/NO + GB + CH]` denied, global default `analytics_storage: granted`;
  ad_* denied worldwide; Clarity still strictly opt-in). A DECLINE now also persists across
  pageviews — previously only `granted` was re-applied from the cookie, so outside the EEA a
  decline would have lasted one tab. Banner copy rewritten in all 9 locales to stay true.
  **Egypt's PDPL is an open question for counsel; reverting is one commit.**
- **The banner now shows ONLY where prior consent is legally required** (2026-08-28, commit
  ea51682). `src/proxy.js` reads Cloudflare's `cf-ipcountry` — IP geolocation is ON for this
  zone, verified with `curl https://macro.care/cdn-cgi/trace` (returns `loc=`) — and writes one
  derived bit, `mc_consent_required`. EEA 27 + IS/LI/NO + GB + CH -> 1; everywhere else -> 0;
  **unknown country fails SAFE to 1**. Tested per country before shipping: no header/DE/GB/CH=1,
  EG/SA=0. This reverses the old `CONSENT_REQUIRED_EVERYWHERE` decision — whose reasoning was
  half right: locale is indeed not residence, which is exactly why this uses IP, since GDPR's
  territorial test is where the data subject IS.
  - Resolved in the MIDDLEWARE, never in a layout: calling `headers()` in a layout opts every
    page out of static rendering, and this site already has a TTFB problem.
  - It costs nothing to measurement: GA's consent state comes from **Google's own** server-side
    geolocation for the `region` default, not from our cookie. Ours only decides banner display.
  - The banner is never removed — the footer's Cookie settings link opens it anywhere.
- **Clarity now runs UNPROMPTED outside the EEA/UK/CH, and the precondition is masking.**
  Enabled 2026-08-28 (commit 173b948) only after verifying Clarity serves `"content":false` —
  masking mode **Strict / "All text is masked"**, confirmed both in the dashboard and on the
  wire. The mapping is in clarity.js itself: `l = xn.content ? 1 : 3` (1 = sensitive fields only,
  3 = everything). **Verify it, never assume it:**
  `curl -H 'Referer: https://macro.care/en' https://www.clarity.ms/tag/uhvoq306ru` — the config
  must read `"content":false`. Clarity's own UI warns masking changes take **up to an hour** to
  appear, and it took ~15 minutes here, so a fresh check right after an edit will read stale.
  Re-check after ANY Clarity project edit: reverting to Balanced silently resumes capturing what
  patients type, and outside the EEA there is no banner to make that visible. A visitor who
  explicitly declined is still never recorded, anywhere.
- **`"not being collected due to your configured project settings"` in the Clarity tag is NOT a
  fault — it is the IP block list.** Clarity → Settings → IP blocking holds one entry ("Mee",
  an Egyptian IP), i.e. the owner's own connection, excluded on purpose. So **the owner can
  never see their own sessions in Clarity**, exactly as their ad-blocker extension makes GA
  `/g/collect` return 503 in their browser and hides their own visits from GA. Both are benign;
  neither means the tag is broken. Test from another network before diagnosing anything.
- **NOTHING GATES ANALYTICS.** Tests, build and smoke were green through both the 16-day
  collapse AND the 72-minute outage on 2026-08-27. The only proof is a live `g/collect` 2xx plus
  an event appearing in Realtime — and note `/g/collect` returns 204 for MALFORMED hits too, so
  204 alone proves nothing.
- **Gating analytics on consent stops the counting, not the traffic.** The 2026-08-12 gate
  withheld every tag until Accept; GA4 active users fell **91% the next day** (expected 343,
  actual 31) while the site served normally — most visitors never answer a banner. The two tags
  are now deliberately unequal: **Clarity stays hard opt-in** (session replay can capture what a
  patient types into an enquiry — that is health data), **GA4 loads under Consent Mode v2** with
  every storage type defaulted to `denied`, so it sends cookieless pings and upgrades on accept.
  The defaults ship as a **raw inline `<script>`, not `next/script`** — verified that an
  `afterInteractive` sibling does not reach the HTML while the loaded tag does, so the first hit
  would escape with no consent state. gtag is only *preloaded* in head; a raw script executes
  during parse, before hydration. Before diagnosing an analytics cliff as a traffic loss, curl
  production and count `gtag`.
- **No fabricated data.** Everything shown must come from real Directus data or be a clearly
  labeled estimate. The branch history removed a lot of demo fabrication (fake AI navigator, fake
  partners, invented "% savings", fake ratings/stats) — do not reintroduce that pattern.
- Bilingual + RTL-correct for every UI change; use logical CSS properties (`ms/me/ps/pe/start/end`).
- Dark mode: prefer explicit `dark:` classes on components; globals.css provides scoped
  inversion defaults (no `!important`, with a `:not([class*="dark:"])` escape hatch).

## Analytics + SERP imagery — hard-won invariants (2026-08-27 night)
- **A GA4 measurement ID is only usable if `googletagmanager.com/gtag/js?id=<ID>` serves it
  STANDALONE.** curl it before ever changing the ID: 200 = usable, 404 = the ID exists only as a
  DESTINATION inside someone else's Google tag. I switched the site to the owner's original
  stream (G-K1R5N10SYS) whose gtag/js 404s -> gtag.js never loaded -> **~72 minutes of ZERO
  collection sitewide** (22:24-23:36), caught by the owner noticing Realtime empty, not by any
  gate. Intermediate fix (load the shared container, config the owner's ID) also failed: the
  container's config fetch for that destination 503s on the wire.
  **Resolution: a NEW owner-controlled stream on the SAME property** — "macro.care website
  (owned tag)", stream 15514158102, **`G-SN8S97PQP9`** (gtag/js 200, 516 KB verified). Script and
  config both use it. Property-level reports aggregate streams, so history is intact and nothing
  depends on the third party's container any more. Verified end to end: a page_view landed in
  Realtime.
- **There is NO gate on analytics.** Tests/build/smoke all passed green through the outage. If
  the ID is ever touched again, the only proof is a live `g/collect` returning 2xx and an event
  appearing in Realtime.
- **Declared favicon sizes must be TRUE.** The icons block declared one 32x32 PNG as 32x32 AND
  180 AND 192 AND 512. Google requires >=48x48 (multiples of 48 preferred) and ignores icons
  whose declared size lies — falling back to the **generic globe**, which is the placeholder that
  shows beside mobile results. Now four real assets (48/180/192/256) downscaled from the genuine
  256x256 favicon.ico. Same rule fixed the Organization schema logo (logo3.png is 6260x1652 and
  was declared 512x512 — now favicon-256.png at its true size).
- **The sitemap now names images** — `localeEntries({image})` -> Next serialises `<image:image>`;
  11,797 `image:loc` entries across 13,178 URLs, all on the `/media` proxy. Since the asset host
  was robots-blocked for the site's whole history, Google has never held ANY Macrocare image, so
  this explicit URL->image binding is the fastest teaching signal. Field names were verified
  against the PUBLIC API first (`catalog.image`, `partners.logo`, `blogs.image`) — a wrong field
  403s the whole query and silently empties a sitemap section.
- **Pages that build metadata BY HAND are the ones that go stale.** A route-by-route sweep of all
  19 live shapes found three the og:image work had missed: `/areas/{district}` and
  `/at-home/{city}` emitted **no og:image at all**, and `/advisory/team/{slug}` pointed at the raw
  asset host with no twitter card. Sweep every shape after any metadata change — do not assume a
  shared helper covers a page that never called it.

## Country pages — the place hierarchy has THREE levels (2026-08-28, commit 8cdbc5f)
`/destinations/{country}` and `/destinations/{country}/{item}` are live, dispatched from the
SAME routes as governorates. Why, measured: a priced country x item pair has a **median 4
providers vs 1** for a city pair, and only **22% rest on a single provider vs 67%** at city
level — the country page is the stronger page, not just the broader one.
- **ISO -> slug is a CODE map** (`src/utils/countries.js`, `COUNTRY_SLUG_BY_ISO`), same reasoning
  as `CATALOG_ROUTE_PREFIX`: routing a country needs a deploy anyway, and keying on ISO rather
  than the translated name stops an indexed URL moving when someone tidies a label. **Countries
  have NO slug field in Directus** — do not go looking for one. Verified no collision with the 53
  published governorate slugs, so the country branch is a zero-query map hit checked first.
- **en+ar only.** All 18 countries with cities carry en-US + ar-SA only, so other locales
  noindex + canonicalise to /en, exactly as /areas does.
- Sitemap 13,178 -> 13,752. The city->country map is fetched **separately** in sitemap.js for the
  reason `modeCatalogs` is: one denied field rejects a whole query, and a permission on
  `countries` must never be able to delete the /destinations and /areas URLs.
- **Provider grid capped at 24 and it SAYS SO.** Egypt has 269 root providers; rendering all of
  them made a 1.2 MB page (capped: 567 KB, in line with the existing Cairo page).
- Two bugs caught in verification, both familiar shapes: passing `generatePlaceSchema` a provider
  COUNT where it maps an ARRAY 500'd the hub *while its metadata rendered perfectly*; and adding
  `country.iso` to the destination query without bumping its cache key made the new up-link
  silently render as plain text from a v1 entry (`destination-detail` -> `-v2`). **Adding a field
  to a cached query ALWAYS needs the key bumped.**

## The non-visible catalog Kinds are blocked on CONTENT, not on a missing surface (2026-08-28)
Evaluated properly rather than assumed. Of 259 published catalog items, the hidden Kinds are:
`medication` 10 (**0 with any description, 0 with an image**), `device` 6 (**0/0**), `property`
6 (**0/0**), `app_service` 5 (5 descriptions, but ~14-25 CHARACTERS each), `emergency` 5 (same),
`subscription` 1, `meta` 1. Their 30 offering links carry **0 prices**.
- So routing them would publish thin pages, and `isThinContent` in the sitemap would drop them
  again anyway. **The surface is not the blocker; the content is.**
- `medication` is separately hard-blocked: the rows are real branded drugs including
  prescription-only ones (Augmentin, Concor, Glucophage) — see the regulatory decision above.
- `property` is **mis-modelled**: medical-project, pharmacy-business, hospital-facility etc. are
  investment/advisory asset types sitting in the patient catalogue. They belong to the
  /advisory surface, not to a treatment route. Not a missing page — a data-modelling artifact.
- `emergency` is the category the MOBILE APP hardcodes (`KEmergencyId`) and should stay app-only:
  publishing "Heart Attack" as a browsable catalogue item on a medical-tourism site is worse
  than not publishing it.
- The only genuine web opportunity is `app_service` (second-opinion, online consultation) — real
  services with real search demand — and it needs written content first, not routing.

## Strategic decisions — settled 2026-08-27 (owner delegated; measured, not assumed)
- **Payments PSP: DEFERRED — no integration on the current line.** The funnel produces bespoke
  quotations, not chargeable totals: the 1,732 priced offerings are negotiated package rates
  (88.5% round thousands, top 15 values = 85% of rows) and 66% of priced city-combos rest on a
  single offering — nothing is chargeable without a human in the loop, so a checkout would
  decorate a quote flow. Payment capture belongs to the target platform's agreement/obligation
  plane (deposits as obligations with due dates). If operations must collect before then: PSP-
  hosted invoice links sent by a coordinator (zero code, no PCI surface on the site).
- **Medicines/devices: NO web publication, NO commerce.** Measured: medication/device/equipment
  kinds are not website-visible, /devices 404s, and their 30 offering links carry ZERO prices.
  Formalized: stays so until a named compliance owner signs off. Do not enter prices on
  regulated kinds — partners_catalog is publicly readable, so a price row PUBLISHES via the API
  even with no route. The has_regulatory flags remain intent-only. Revisit only on the target
  platform's credential/conformance plane.
- **URL renames: CLOSED — the structure is FROZEN.** /treatments/{cat}/diseases/{slug} already
  308s to /treatments/{cat}/{slug} and bare /diseases/ 404s (measured live), so the glossary
  rename is effectively shipped. No categories+specialties merge on the current line — it would
  rewrite indexed URLs for no measured gain; any restructuring belongs to the target-platform
  cutover contract. Slug casing stays fixed in-page, never by redirect.
- **Analytics: the site configs the OWNER'S GA4 property (G-K1R5N10SYS) as of config.js 2026-08-27.**
  The old G-XXVJN7RG7J belongs to a property invisible to the owner's Google admin (verified:
  account search returns only Macrocare 489426707); the owner's data flowed only via a shared
  Google tag (GT-K5LS3QWD) that is READ-ONLY to the owner. GA event-data retention raised
  2 -> 14 months. Search Console had NO macro.care property under the owner's login (only
  datac.com) — property https://macro.care created 2026-08-27, verify via the GA method after
  the ID switch deploys, then link GA<->GSC and submit the sitemap.
- Standing sequence orders: the target platform stays ON HOLD; translations are the LAST step
  after target Macrocare completes; Chatwoot and filebrowser stay as-is in the unified project.

## Corebase (the new platform line — stages 1–4 done 2026-08-18)
- **Repos (all private, github.com/h-khalid-h):** `corebase` (kernel + migration),
  `macrocare-platform-web` (clone of macrocare-next @ fa1f09d + adapter scaffolding),
  `macrocare-platform-app` (clone of MCmobileAPPs @ c08da8d, full 362-commit history).
- **Local instance:** `corebase/docker-compose.yml` — Directus **12** (latest) + Postgres 16,
  ports 8055/5433. v12 enforces license tiers (unlicensed = 25 collections / 5 flows); the
  owner's **Open Innovation Grant key lives in `corebase/.env`** (gitignored,
  `LICENSE_KEY` env; renews 2027-08-12). `/server/health` is auth-gated on v12 — probe
  `/server/ping`.
- **Kernel + domain packs (healthcare is NOT hardcoded):** `scripts/apply-schema.mjs`
  is the DOMAIN-NEUTRAL kernel (29 `cb_*` collections; nothing names a vertical);
  `domains/healthcare.mjs` is a declarative pack (choices / fields / flags / notes)
  applied with `node scripts/apply-domain.mjs healthcare`. A pack may extend kernel
  enums and add fields, never create or rename kernel collections. Another vertical =
  another pack file, not a fork. Shared mechanics live in `scripts/lib-schema.mjs`.
  Build order: apply-schema → apply-domain → seed-ontology → migrate → migrate-seo →
  configure-dashboard → verify. Whole chain re-verified from an empty DB 2026-08-18.
- **Postgres uses a NAMED VOLUME (`corebase_pgdata`), not a bind mount.** macOS Docker
  file sharing hands `./instance/pgdata` to the wrong uid after a Docker restart —
  postgres then refuses to boot with "data directory has wrong ownership", and the
  failed start recreates a stub dir that mimics a wipe problem. The named volume also
  keeps the database (incl. migrated PII) outside the repo tree.
- **Schema is code:** `node scripts/apply-schema.mjs` (re-runnable) builds the typed `cb_*`
  collections; `seed-ontology.mjs` seeds 9 languages; `migrate-from-macrocare.mjs`
  (READ-ONLY source, wipe-and-reload idempotent) + `verify.mjs` (the gate — counts, FK,
  Arabic-mangling, joined reads). Run migration/verify with
  `NODE_OPTIONS=--dns-result-order=ipv6first` (dead-edge workaround) and
  `DIRECTUS_SOURCE_TOKEN` in env.
- **Migrated + verified (all green):** 19 markets, 62 cities, 74 districts, 101 concepts,
  12 resource types, 270 resources, 107 orgs, 241 people (490 specialty links),
  474 facilities, 3,070 offers (11 links skipped — unmapped providers, documented),
  2,135 intents (PII — stays in gitignored `instance/`), 241 posts. Assets = phase 2
  (`legacy_image`/`legacy_logo` kept).
- **Directus silently drops unknown keys on insert** — a junction insert with wrong field
  names created rows full of nulls, no error. After any M2M load, verify with a joined
  read, never a row count.
- **`MCmobileAPPs` was a SHALLOW clone** — pushing a clone-of-a-shallow-clone to a new
  remote fails with `remote unpack failed: index-pack failed` ("did not receive expected
  object"). Fixed via `git fetch --unshallow` (now 362 commits). If a push fails that way,
  check `git rev-parse --is-shallow-repository` first.
- Decision log: `corebase/docs/DECISIONS.md`. Web adaptation contract:
  `macrocare-platform-web/docs/COREBASE-ADAPTATION.md` (adapter-first, smoke parity is the
  gate, cutover needs explicit owner sign-off).

## Corebase channel coverage — the only honest migration metric (2026-08-20)
- **`node scripts/corebase-coverage.mjs`** (in `macrocare-platform-web`) builds and
  smokes with `DATA_BACKEND=corebase` and the legacy backend on a **closed port**, then
  counts surviving routes. Currently **80/80**, with legacy also 80/80. Both must stay green.
- **The `.next/cache` wipe inside it IS the measurement.** The cache persists across
  builds and holds fetch responses for their whole revalidate window, so a Corebase build
  silently replays the previous LEGACY build's data: pages that never touched Corebase
  return 200 with real content. Two readings of "53/56" and "56/56" were inflated this
  way; the true cold-cache score at that moment was 54/80. Never trust a coverage number
  from a warm cache, and never diagnose a backend swap by looking at the page.
- **A degrading catch must never swallow a bug.** `rethrowIfBug()` in `utils/dataBackend.js`
  re-throws ReferenceError/TypeError/SyntaxError. `corebaseCatalog.js` used `cbAssetUrl`
  without importing it — every catalog detail page failed in Corebase mode, and the catch
  rewrote it as "Error occurred while fetching catalog details", so it read as a backend
  outage. One import fix moved coverage 54 → 62.
- **Dependent queries need ONE cache entry.** Placement ids are only meaningful against
  the places they were read with. Cached separately their lifetimes drift, and a stale
  placements response replayed against fresh places matched nothing — /destinations
  rendered empty in 8 of 9 locales while /en happened to hold a matching pair, and smoke
  stayed green **because it only tested /en**. Every index page is now smoked in all nine
  locales; locale changes the query, so it is not cosmetic coverage.
- **Curation is not a boolean on the entity.** `governorates.is_featured` is single-channel,
  unordered, and states a fact about Cairo that is not true. Corebase uses
  `cb_channels` + `cb_placements` (channel × slot × subject × rank, optionally locale- and
  date-scoped), in a third visible `Channels` folder.
- **Polymorphic children are GONE — one entity table made that whole bug class
  unrepresentable.** Under the typed kernel `cb_media` and `cb_placements` addressed
  subjects by (collection, id), so nothing cascaded and reloading the graph orphaned every
  row. The generic kernel has one `cb_entities`, so both are real `CASCADE` foreign keys.
  Re-running ingestion still discards curation — the rows are now deleted by the cascade
  rather than stranded. **`seed-curation.mjs` and `build.mjs` do not exist** (checked
  2026-08-31); the orchestrator is the `build` script in `corebase/package.json`, and
  curation is seeded inside `from-source-records.sql` with everything else. The `cb_`
  prefix in this bullet is also historical — the kernel's tables are unprefixed
  (`entities`, `placements`, `media`, `channels`).
- **A Directus relation can exist with NO database foreign key, and everything looks
  right.** `meta` is what the Studio and API traverse; `schema` is the constraint. With
  `schema: null` a joined read works, the Studio renders the list, and nothing prevents an
  orphan — Directus applies its own `one_deselect_action: nullify` instead of a cascade.
  Eight relations (every child of `cb_entities`) were in that state, which is how
  `enquiry_about` edges ended up with a NULL source. Two traps: a re-runnable
  `POST /relations` returns "already has an associated relationship", so a tolerant helper
  repoints the metadata and never replaces the old FK; and **a meta-only
  `PATCH /relations/...` silently DROPS the foreign key** — measured, `schema` goes from
  present to null. A `PATCH` cannot add one either. Only DELETE + POST (with `one_field`
  in the same payload) yields both, and it is non-destructive: 136 placement rows, 136
  after. `lib-schema.addM2O` self-heals this and `verify.mjs` fails on any unenforced
  relation.
- **A provider's place is usually a DISTRICT** (282 of 296). Any city-scoped Corebase query
  must match the city *or any district whose parent is that city*; `place.slug = cairo`
  alone returns 11 providers and looks perfectly healthy.
- **Kernel slugs are namespaced, URLs are not** — `sp-` on specialty concepts, `district-`
  on district places, because cb_concepts and cb_places each hold several kinds in one
  table. Strip/add the prefix in the reader and nowhere else.

## Corebase conformance — measure it, never assert it (2026-08-21)
- **`node scripts/check-conformance.mjs` is the only honest answer to "is Corebase
  complete?"** It checks the live instance against the primitive set the design
  record freezes (v0.1–v1.4), naming the section that froze each. Its FIRST run
  reported **6 primitives missing and 9 empty** against a kernel I had already
  called complete. Now 32 primitives, 0 missing, 0 empty, 31 collections.
- **A declared-and-unused primitive is a failure, not a placeholder.** The five
  runtime primitives are the only exemption, because an affordance is a proposal
  against one version of reality and expires — forcing rows at rest would make
  the system retain stale proposals to look populated. Each names the test that
  exercises it and the checker verifies that file exists, so `transient` cannot
  become an excuse.
- **`aggregate[count]=id` returns nothing for a string-keyed collection.**
  `cb_languages` is keyed by `code`, so nine rows read as EMPTY and would have
  sent someone hunting for data that was already there. Count on `*`.
- **A SOURCE RECORD IS NOT REALITY.** Ingestion writes the row verbatim to
  `cb_source_records` (hashed, so an unchanged re-read is recognised), records
  why Corebase believes it in `cb_evidence`, and records the learning in
  `cb_events`. Roughly three extra rows per entity — the price of answering "why
  does Corebase believe this?", which is the whole difference between an OS and a
  copy of someone else's database.
- **`cb_mappings.authority` is PER ATTRIBUTE, never per source.** A CRM may own a
  name while finance owns a credit limit; declaring authority at source level
  forces a choice between two systems each right about different things, and
  whichever loses drifts silently.
- **Re-ingestion is SAFE under the typed kernel, and the old warning was about a
  kernel that no longer exists** (verified 2026-08-31). Entity ids are DERIVED
  FROM THE SOURCE, not generated — `md5('wikidata:' || <source id>)::uuid` with
  `ON CONFLICT (id) DO UPDATE` — so the same source row yields the same id on
  every run and anything keyed to it survives. Three independent checks agree:
  the deterministic id expression, `placements` holding 129 rows across
  re-ingests, and a removal sweep that deletes only entities traced to NO source
  record (and prints the count, because a removal of a hundred thousand is a bug
  and a removal of three is Tuesday). The FKs really are `CASCADE`
  (`placements_subject_fkey`), so this rests on the ids being stable — change
  how an id is derived and curation IS destroyed, silently, which is the real
  hazard to guard.
  **THE FOLLOW-ON CHAIN THIS NOTE USED TO NAME NO LONGER EXISTS** (checked
  2026-08-31): `build-projections`, `ingest-media`, `seed-curation` and
  `derive-reality` were scripts of the earlier generic `cb_*` kernel and are not
  in `corebase/core/scripts` — the whole directory is 15 files, and `ls` settles
  it in a second. Under the typed kernel, `ingest.mjs` reads
  `core/ingest/from-source-records.sql` and runs it as ONE psql invocation whose
  last three statements are `rebuild_entity_text()`, `rebuild_entity_edges()` and
  `rebuild_field_choices()` — transformation and derived models rebuild together
  or not at all. So there is no chain to forget, and the end-game after a read is
  just `npm run build`. I repeated the old sequence to Hassan from this note
  before checking, which is the point: a note that outlived its architecture is
  more dangerous than no note, because it is believed.
- **Memory refuses a small sample.** 30 price patterns written, 159 procedures
  skipped for having under ten priced offers. Every row carries sample size, what
  it was derived from, a confidence never equal to 1.0, and a 90-day expiry.
- **Five reconciliations are deliberately OPEN** — providers whose stated
  governorate contradicts their district's parent. Choosing either silently
  publishes a provider in the wrong city, which production already does on ~310
  URLs. Only 5 of the 8 known cases surface; three reference districts outside
  the ingested set.
- **Frontbase names no vertical, and a grep gate proves it.** The live-instance
  neutrality test passed the whole time the renderer contained
  `typeByKey.get('enquiry')`, because the instance under test was healthcare.
  `source-neutrality.test.mjs` reads the CODE over executable lines only.
  Submission types are found by `cb_types.accepts_submissions`, summaries by
  `summary_attribute`, agent guidance by `cb_channels.config.llms_notes`.
- **A channel is offered only its own packs' submission forms.** Without the pack
  scope, the freight load board rendered a healthcare "Enquiry" form.

## Corebase/Frontbase — invariants from the 2026-08-21 completeness pass
- **Directus IGNORES every transform on an SVG.** `?width=320&format=webp` returns the
  untouched original — same bytes, same content-type (measured: identical 3,191,471 bytes
  either way). The legacy corpus held 542 SVGs / 488 MB, 175 over 1 MB, largest 4.5 MB,
  because they are traced photographs and wordmarks, not icons — so a 320px card shipped up
  to 4.5 MB. `normalize-media.mjs` rasterises anything over 64 KB to WebP at 2x its declared
  size (SVG payload behind references: 240.6 MB → 1.2 MB; pages now 0.35–0.50 MB). Small
  vectors stay vectors. **Rasterising is destructive: the output was compared against
  Chrome's render side by side before being trusted**, because these files composite base64
  PNGs through an `feColorMatrix` inside a `<mask>` and librsvg's filter support is
  incomplete — a plausible way to silently store a blank image. Redo that comparison if you
  change the render options; stats cannot tell a faithful sparse render from a dropped layer.
- **Directus extracts no width/height for SVG**, so `file.width` is null and no renderer can
  set intrinsic size. Recoverable from the root element — and via librsvg for what the
  attribute parser cannot read (`width="1e3px"`, valid CSS in scientific notation).
- **`special: ['file']` is an interface, NOT a relation.** Without a registered relation
  `fields=file.width` traverses nothing and Directus returns the whole selection as ABSENT
  rather than erroring, so it reads as missing data.
- **A `POST /files/import` can return 200 with an id and no bytes** — `filesize` and
  `filename_disk` both null, `/assets` then 500s. Nothing throws, so the run counts a
  success; that is how a blog hero and a practitioner logo shipped as broken images. Read
  the row back and insist on bytes. The reuse path must check too, or the emptiness becomes
  permanent. And a refill must carry the source's content-type: an untyped Blob with an
  extension-less name is stored as `application/octet-stream`, which Directus refuses to
  transform, so the file serves full-size forever while looking healthy.
- **An explicit field list in OUR OWN installer has the same trap as Directus permissions.**
  `install-pack.mjs` built its `cb_types` payload from a hand-written whitelist, so a pack
  declaring `offers_node` on three types installed "successfully" and the value never
  arrived — Directus drops unknown keys on write without erroring. The payload is now
  derived from `/fields/cb_types`, and a pack property the kernel cannot store is a hard
  error.
- **A source record is only provenance if it can be traced back.**
  `cb_source_records.source_collection` held the Corebase TYPE KEY (`country`, not
  `countries`), so no row could be re-read or re-hashed — "why does Corebase believe this?"
  was unanswerable while appearing answered. `cb_mappings` must also key on
  (source, collection, TARGET TYPE): `partners` becomes provider + branch + practitioner,
  and keying on the collection alone left two thirds of the interpretation undeclared.
- **A hash cannot be compared unless the SELECTION is reproduced.** Ingestion reads deep
  (`address.district`, `translations.name`); a plain re-read returns those as raw ids
  (`address` a uuid, `translations` `[1439]`) — structurally incomparable, and 34 of 40 rows
  read as "changed" minutes after ingestion. Reconstructing the selection from the payload
  shape fixed 31 and failed silently on three-level nesting and geometry columns, so the
  selection is now RECORDED at read time in `cb_source_records.source_fields`.
- **Where a price may be published is a fact about the schema.org @type, declared on the
  type.** schema.org defines `offers` on neither `MedicalProcedure` nor `MedicalTest`, so
  markup on the entity node validates, is ignored, and publishes nothing —
  `cb_types.offers_node` says `entity` / `separate` / `none`. A renderer that knew that rule
  would have a healthcare fact compiled into a neutral component.
- **`object-fit: cover` on a card thumb is the share-image bug in a different place.** It
  centre-crops to fill a fixed box; with 940 portrait to 531 landscape it cropped the face
  out of the majority of cards. Square box + `contain` + neutral background.
- **An o2m traversal in a Directus PERMISSION filter is SILENTLY IGNORED.**
  `{ cb_usages: { _some: { subject: { status: published } } } }` is accepted, stored
  verbatim, and does nothing: with it live, anonymous `GET /files?limit=-1` still returned
  all 1,212 rows and every withheld asset served 200. The same expression in a QUERY filter
  works. A plain column comparison (`folder _eq`) IS applied — measured in the same request,
  1,212 of 2,397 returned. So enforcement belongs on columns, and anything derived needs a
  maintained column plus a gate; `reconcile-asset-visibility.mjs` does it in BOTH directions
  because a one-way sweep breaks every image the moment an operator publishes something.
- **A database CASCADE is defeated by `one_deselect_action`.** It defaults to `nullify`,
  which Directus applies in the APPLICATION layer — it NULLs the child's key and only then
  deletes the parent, so the constraint never fires. `cb_relations.source` was
  `on_delete: CASCADE` (`confdeltype='c'` in pg_constraint) and still left edges with a NULL
  source every time. Having the FK is necessary and NOT sufficient; both settings must agree.
- **Probing for an anonymous WRITE grant: only POST discriminates.** 403 refused, anything
  else granted (400 = past permissions, payload rejected; verified by planting a create
  grant and watching cb_projections move 403 → 400). A bulk `PATCH`/`DELETE` on the
  collection endpoint 400s on payload shape BEFORE permissions, so it reports every
  collection writable; a single-item `PATCH` against a nil id 403s whether or not the grant
  exists. And `/files` inverts it — a bodiless POST 400s before permissions, so that probe
  needs a real multipart body.
- **`indexed` on an attribute means SEARCHABLE, and translated values need a locale.**
  Names live in `cb_entity_translations.values` (JSONB), which Directus cannot filter without
  hanging, so `cb_projections` is the only route — and it originally held untranslated
  attributes only, making the one field anybody searches by the one field unreachable.
  Projections of a translatable attribute carry `cb_projections.locale`, or an Arabic name
  matches an English query.
- **UI chrome belongs on `cb_languages.ui_labels`, not on the channel.** "Next" means the
  same thing on a clinic site and a freight load board, so it is translated once per language
  (21 keys x 9 languages); a channel overrides via `config.labels` only when it has its own
  voice. Values are TEMPLATES with `{placeholders}` — concatenating "Page" + n + "of" + m is
  ungrammatical in most of the nine and unreadable in Arabic.
- **A display template on the COLLECTION is overridden by one on the FIELD.** `addM2O` set
  `template: '{{id}}'`, so all 47 relational fields rendered 36-character uuids; removing it
  only affects NEW fields, because `addField` is tolerant. The stored field templates had to
  be cleared, not just stopped.
- **A layout does not receive its child route's params.** A locale fallback written in
  `app/[locale]/layout.jsx` sees `path` as undefined, so `/doctors/dr-hany-elbarbary`
  redirects to `/en-US/doctors` and drops the slug silently. Only the page sees the whole
  path — so the layout renders a shell and the page redirects.
- **A repo with no `.gitignore` is unpushable, and you find out at the first push.**
  `frontbase` had 10,144 tracked files of which 10,115 were `node_modules` and `.next`. One
  of them — `@next/swc-darwin-x64/next-swc.darwin-x64.node`, 114.2 MB — exceeds GitHub's
  hard 100 MB per-file limit, so the push was rejected by a PRE-RECEIVE hook and no later
  commit could fix it (the blob is in an ancestor). It took a history rewrite:
  `FILTER_BRANCH_SQUELCH_WARNING=1 git filter-branch --index-filter 'git rm -r --cached
  --ignore-unmatch -q web/node_modules web/.next' --prune-empty --tag-name-filter cat --
  --all`, then drop `refs/original/*`, expire the reflog and gc — 14 commits preserved,
  .git 200 MB → 224 K. Check `git ls-files | wc -l` before the first COMMIT, not the first
  push. Both platform repos are private under `h-khalid-h`: `corebase`, `frontbase`.
- **`pgrep -f <pattern>` MATCHES THE SHELL THAT RUNS IT.** A wait loop written as
  `until ! pgrep -f build-field-stats; do sleep 30; done` never terminates: the shell
  executing it has `build-field-stats` in its own command line, so the pattern always
  matches and the condition is never false.
  **IT HAPPENED AGAIN ON 2026-09-09, FOUR TIMES OVER, WITH THIS NOTE ALREADY WRITTEN.**
  `while pgrep -f "core/scripts/ingest.mjs"; do sleep 90; done` — each waiter's own
  command line contains the pattern, so each matched itself AND the other three. They
  outlived the ingest by over an hour and reported it as still running; `ps aux | grep
  "[i]ngest.mjs" | wc -l` returned 2 and those 2 were the waiters. Hassan spotted it from
  the task list, not me. Escaping the dot (`ingest\.mjs`) does nothing — the shell's own
  argv holds the escaped form too. **Wait on a database fact instead:**
  `SELECT count(*) FROM pg_stat_activity WHERE datname='corebase' AND xact_start IS NOT
  NULL` answers "is an ingest running?" without any process name, and no query can
  contain itself. It cost three separate stalls in one
  session, and each looked like the job it was waiting on had hung — the job had
  finished minutes earlier. `converge-all.sh` already allows for it (`live <= 1`,
  because `pgrep -f converge.sh` matches `converge-all.sh` too). Wait on the artefact
  instead of the process name — a sentinel file, a line in the log, a row in the
  database — or match a pattern the waiter itself cannot contain.
- **A gate that cannot take its measurement must FAIL, never skip.**
  `check-representation.mjs` printed six 403s, rendered an empty table and exited ZERO.
  `verify.mjs` printed `~ source unreachable` seven times and said *all checks passed*.
  Both now exit non-zero. Related: `check-scripts-runnable.mjs` fails if any script names a
  collection that does not exist — 14 once did, including the build orchestrator.
- **`npm test` ran three of nine test files** in Frontbase; the structured-data and
  source-neutrality gates were in no script at all. `test/run-all.mjs` enumerates the
  directory and fails on any file not in a group, so a test joins the suite or breaks the
  build.

## Corebase — invariants from the 2026-09-08 contact-plane pass

- **`temp_buffers` DEFAULTS TO 8MB AND IS THE ONLY CACHE A TEMP TABLE GETS** — a
  temp table does not use shared_buffers. Nine ingest statements each scanned
  1,350,644 `osm_healthcare` rows, detoasting a whole JSONB payload to reach four
  strings; the fix was to open the payload ONCE into a narrow temp table, and
  with the default in place that made it SLOWER — building it took 7m11s and the
  first statement to read it 25m58s, worse than the scan it replaced. Set
  `temp_buffers` and `work_mem` at BEGIN, before the session touches a temp
  table, which is the only moment Postgres allows it. 13 min -> 3.
- **`grep -c` COUNTS MATCHING LINES, NOT OCCURRENCES**, and it bit twice in one
  session. A sitemap with no line terminators reported "1 url" where python
  counted 40,000 — very nearly filing altibbi's 102,658 practitioner entries as
  a dead source. `grep -oc` is the same trap: `-c` overrides `-o`.
- **A GATE ROW IS AN OCCURRENCE, NOT AN ENTITY.** `check-corpus-coverage`
  reported 150,991 rows carrying `hospitalAffiliation` and the distinct
  practitioners were 7,183 — bookimed repeats each doctor across ~21 listing
  pages. Count DISTINCT on the identity, never rows in a stats table.
- **`adopt` NAMES COLLECTIONS FROM `kinds` AND FROM JUNCTIONS IN
  `kind_relations`. A PLANE IS NEITHER.** contact_points, postal_addresses and
  geo_points held 588,053 / 584,179 / 1,164,018 rows and were unreachable through
  the API entirely. `STILL UNORGANISED` exists to catch that and never printed,
  because adopt was ending early on a relation it could not register — one
  failure masking another.
- **DIRECTUS ADDRESSES A COLLECTION BY A SINGLE PRIMARY KEY COLUMN.** A junction
  with a COMPOSITE primary key fails with "You don't have permission to access
  collection ... or it does not exist" — a message about permissions for a
  problem about shape. Every junction here carries a surrogate `id` and a UNIQUE
  on the pair.
- **`rebuild_entity_edges` IGNORED JUNCTION RELATIONS** — it built only from
  `fk_column`. All four junctions produced ZERO edges, so /facilities/pharmacy
  rendered 200 with none of its 361,895 pharmacies and a doctor's page could not
  say where they work. Edges 1,489,293 -> 2,726,645.
- **A SWITCHBOARD IS TOLD FROM A REAL NUMBER BY SHARE, NOT BY SOURCE NAME.** The
  crawled corpus contributes two phone values: vezeeta's 16676 on 100% of its
  136,373 practitioner nodes, and bookimed's three sales lines as a JSON ARRAY
  that `->>` renders as a literal string. altibbi's most repeated number is on
  0.8%. A value on more than half a source's practitioner nodes is that source's
  own line. **This is NOT the rule for OSM**, where 16 numbers sit on 200+
  facilities each and every one is a real pharmacy chain — a chain is a fraction
  of a map, a switchboard is the whole of a site.
- **NUMBERED STREETS ARE REAL.** An assertion refusing any OSM street matching
  `^[+0-9]+$` cost a 1h15m transaction: 310 features have a genuinely numeric
  `addr:street` because San Clemente del Tuyú and Villa Cañás number their
  streets. Separately, `addr:housenumber` is a catch-all — 3,659 features carry
  it and nothing else, holding phone numbers and facility names, and a further
  9,009 had a bare number written into a column called `street`.
- **A DECLARED TARGET THAT PRODUCED NOTHING IS A FAILURE.** `mapping_fields` says
  which source fields fill the contact plane; the ingest asserts each declared
  source put at least one row there. It caught a `\\(` in a standard-conforming
  SQL string (a literal backslash — the regex matched nothing, inserted 0 rows,
  raised nothing) and later caught a declaration with no code behind it at all.
- **A SOURCE DECLARED WITH NO COLLECTION IS INDISTINGUISHABLE FROM ONE WITH
  NOTHING TO GIVE.** Eleven of twenty-two were in that state; one held 102,658
  practitioner entries. `sources` now either says how to read a source or why it
  is not read, and `gate:kernel` enforces it. **A homepage proves nothing** —
  altibbi's yields Organization/WebSite/WebPage and its directory entries yield
  Physician with name, address, telephone and specialty.
- **A CONCEPT PUBLISHED BECAUSE IT EXISTS, RATHER THAN BECAUSE ANYTHING IS IT, IS
  A SOFT 404.** 24 of 31 facility types had no published member and rendered a
  heading and a breadcrumb. Status is derived in the ingest from whether anything
  published is that type, so it corrects in both directions.
- **THE PUBLISHED PHARMACIES ARE NOT PROVIDERS.** A legacy `partners` record
  becomes one of three kinds — 474 published branches, 217 doctors, 92 providers
  — so a junction keyed on `providers` cannot classify the published estate.
- **FRONTBASE MUST BE TESTED ON A WIPED `.next` CACHE.** A warm cache replays the
  previous build's fetches; a stale build reported soft 404s on pages that were
  by then 986 characters long.

## Corebase — invariants from the 2026-09-09 production-PII pass

- **WITHHELD IS A PROPERTY OF THE KIND, AND A ROW'S OWN STATUS CAN NEVER
  OVERRIDE IT.** `media` was public when `subject.status = 'published'`, with no
  check on the subject's KIND — safe for as long as every subject was a public
  kind. Production's medical records ended that: `document` is withheld, 147 of
  the 154 carry production's own `published` status, and they hold 337 uploaded
  scans and PDFs. Under the status-only rule every one was anonymously listable,
  swept into the PUBLIC asset folder by the reconciliation, and servable at
  `/assets/<id>`. This is the THIRD table to need the kind gate beside the status
  gate, after `entities` (which carries every row's name) and the
  identifier/alias pair. Fixed in six places — the grant, the folder
  reconciliation, and four assertions — because a rule expressed in one place and
  measured in another is a rule that drifts. Anonymous media 1,656 -> 1,320.
- **NOT ROUTING A KIND AND NOT CARRYING IT ARE DIFFERENT DECISIONS.** The ingest
  carried treatment/diagnostic/service and skipped 19 published catalogue rows
  whose kinds are deliberately unrouted (app_service, emergency, property, meta,
  subscription). Defensible while the ingest moved published content only; wrong
  the moment bookings came, because **46 of 218 bookings pointed at those rows**
  — chat, call, consultation, second-opinion, emergency call-outs — and each said
  only that somebody booked something. They now arrive as DRAFT, so nothing
  reaches the anonymous surface by being carried, and the standing decision that
  they get no route is untouched.
- **A LOCALE IS NOT ALWAYS A LANGUAGE TAG.** `languages` is keyed on BCP-47
  (`ar-SA`); the site's URL carries only the subtag (`/ar`), and the enquiry form
  stores what the URL said. The whole 2,410-row insert aborted on the first `ar`.
  `language_for_tag()` resolves an exact match, then a UNIQUE subtag match, then
  NULL — it will not choose between `ar-SA` and `ar-EG`, proven by seeding
  `ar-EG` inside the migration and asserting `ar` becomes unresolvable.
- **A SELF-REPORTED NUMBER IS `claimed`, NEVER `observed`.** 24 profile heights
  run 50cm–181cm and one pairs 135.59cm with 999.12kg. Marked `claimed` that is a
  wrong self-report; marked `observed` it is a clinical measurement and no
  aggregate built on it can be trusted. Nothing is dropped or corrected — the 12
  implausible ones are counted and reported so a person decides.
- **AN M2A JUNCTION NEEDS A RESOLUTION LADDER, NOT A CAST.** `bookings_catalog`
  addresses three collections three ways: catalog and specialties by uuid,
  `partners_catalog` by INTEGER — and the kernel does not keep that integer, it
  derives `md5('offering:'||catalog_id||':'||partners_id)`, and only builds the
  offering when the treatment is a `resource` (38 of 85 booked pairs). Casting
  the raw value to uuid failed loudly on "10"; the quieter failure was resolving
  the 67 uuids and reporting 218 bookings migrated with 158 no longer saying what
  they were for. Ladder: offering -> listing -> the treatment -> the partner,
  each rung true and less specific, floor always holds. 218/218.
- **A FAN-OUT THAT RUNS BEFORE ITS ENTITIES EXIST TRACES NOTHING, AND CONVERGES
  ON THE SECOND RUN.** 8d is one CASE over the whole corpus for performance, and
  it runs before the patients/encounters/documents are inserted, so its join
  found nothing — 3,998 PII entities with no provenance. They fan out at the end
  of their own section instead. The same ordering makes them **permanently
  invisible to the 8e removal sweep** (when it looks, no patient is traced, so
  the kind is not in its candidate list), so that sweep is repeated, scoped,
  after the fan-out — otherwise a booking deleted upstream survives forever.
- **`read-source.mjs macrocare.directus directus_users` MEANT "READ ALL 1,516
  COLLECTIONS".** The filter is `--only <prefix>`; positional arguments were
  silently ignored. It looked exactly like a hang — no output for ten minutes, no
  TCP connections, low CPU — because the first thing an unfiltered run does is
  ask four crawler sitemaps what they hold. Two compounding blindnesses:
  `cmd | grep | tail` is block-buffered, so the diagnostic output never appeared.
  The script now exits 2 on any argument it does not understand.
- **`channel_entities` WAS THE LAST COMPOSITE PRIMARY KEY** and Directus could
  not address it — "You don't have permission to access collection ... or it does
  not exist", a permissions message for a problem about shape. Surrogate `id` +
  UNIQUE on the pair, and 0174 asserts no composite PK is ever added again.
- **A vocabulary table is neither a kind nor a junction, so `adopt` cannot see
  it.** `request_form_aliases`, `blood_group_aliases`, `source_channel_map` and
  `channel_entities` were all reported by STILL UNORGANISED — the guard working
  exactly as the contact plane's absence taught it to. Placed by hand in
  `adopt.mjs`; a new alias table needs a line there or it is invisible.
- **The header note that said "NO PII" was true when written and false when
  read.** It claimed inbox, bookings and medical_records appear nowhere in
  source_records. All three are now carried deliberately, into `is_public=false`
  kinds, because target Macrocare REPLACES production — anything left behind is
  lost at cutover, which is not the same as protected. Verified closed: 403 on
  the bytes, empty on every listing, 0 rows in entity_text and entity_edges.

## Corebase/Frontbase — invariants from the 2026-08-21 search pass
- **An accepted Directus expression is not an APPLIED one — measure the result AND the
  time.** Two conditions inside one relational traversal are silently ignored: every
  spelling of `filter[projections][_some][_and][0][…]&…[1][…]` and its JSON equivalent
  returns HTTP 200 with the **unfiltered count**, in the same ~39ms an unfiltered read
  takes, while a SINGLE condition on the same traversal takes 1365ms and returns the right
  rows. Nothing errors. This is the third of a family (the o2m permission filter, the
  meta-only `PATCH /relations` dropping the FK, now this). Splitting into two top-level
  conditions is NOT equivalent — each `_some` may match a different child row. Fix:
  `cb_projections.token` stores `attribute_key=text_value` pre-joined so a facet is one
  `_eq`. Every filter gate now carries a NEGATIVE TWIN (an impossible value must return 0),
  because **"returns everything" is a failure that reads as success**.
- **`filter[id][_in]` has a hard ceiling and it is reached by ordinary queries.** Resolving
  a search to entity ids and passing them back produced, measured: `cardiology` 170 ids /
  6.1 KB / 200; **`hospital` 443 ids / 16.1 KB / HTTP 431**; `a` 1,732 ids / 62.7 KB / 431.
  Search did not degrade — it broke, and only for the terms a visitor is most likely to
  type, so every hand-picked test term passed. Keep id lists to ONE PAGE (~24) or batch at
  100; anything unbounded must be expressed as a server-side traversal instead.
- **Search belongs on `cb_entity_translations`, not on `cb_entities`.** There the text, the
  language and the attribute are plain columns, so all three conditions apply (~28ms); via
  the entity traversal only one condition survives, so the locale could not be pinned.
  Restricting `attribute_key` to the `indexed` attributes is what makes results mean
  anything: unrestricted, "hospital" matched **414** entities on article body prose and
  ranked a blog post first; restricted, **75** — the ones actually named that. Count with
  `aggregate[countDistinct]=entity`, or a practitioner matching both `name` and `title` is
  counted twice.
- **A sitemap is only as good as the URLs in it, and nothing was checking them.**
  `test/published-urls.test.mjs` reads the served sitemap, strips the production host,
  and refetches a STRATIFIED, DETERMINISTIC sample against the build under test — with
  `redirect: 'manual'`, because a 308 in a sitemap IS the defect and following it would
  report the destination's 200. Stratified by (locale x route shape) with a floor of one
  per stratum: the population is lopsided, so a flat sample is ~all providers and an
  entirely dead page type passes unnoticed.

## PRODUCTION DATA WAS CORRUPT IN 9 FIELDS — FIXED AND VERIFIED LIVE 2026-09-09
- An earlier copy script passed JSON through shell interpolation and stripped the
  backslash off every escape (the incident already noted under Conventions). Surviving
  damage, measured across the whole source corpus 2026-08-20:
  **`partners_catalog_translations` only — 2 fields with a stripped `\uXXXX`, 4 with a
  stripped `\n`**, all on advisory listings.
- **It is live and visitor-facing**: macro.care/en/advisory/opportunities/orthopedic-surgical-center-new-cairo
  renders "New Cairo **u2013** Fifth Settlement", and its inclusions render as one run-on
  sentence because the line breaks separating the three items are gone.
- The 2 other `u[0-9a-f]{4}` hits (`partners_translations`) are **Private Use Area**
  codepoints inside `data-section-id="..."` attributes — editor metadata, never displayed.
  Do NOT "restore" those; it would write an icon glyph into an HTML attribute.
- Corebase repairs this on ingest (`corebase/scripts/lib-text.mjs`, every change printed),
  so the new platform was always going to be clean.
- **REPAIRED ON PRODUCTION 2026-09-09 with Hassan's go-ahead.** It was NINE fields, not
  six — the earlier count missed `id=1 exclusions` and `id=7 inclusions`, and missed
  `id=1 summary` entirely because its `u2019` sits MID-WORD (`facilityu2019s` =
  "facility’s"), so a rule anchored on a word boundary never saw it.
  - Restored only the three codepoints actually present — `u2013`->–, `u2014`->—,
    `u2019`->’. A blanket `u[0-9a-f]{4}` rule would INVENT characters from four
    ambiguous digits, which is the same class of mistake that caused the damage.
  - A stripped `\n` leaves a bare `n` where the break was, and restoring it is the
    dangerous half: replacing every `n` turns "million" into "millio". The rule is
    narrow — word-char or sentence punctuation, then `n`, then a CAPITAL or DIGIT —
    and every one of the 17 edits was printed and read before a byte was written.
  - Originals saved to `/tmp/patch/ROLLBACK-originals.json` first; rollback is one PATCH.
  - Written as `curl -d @file`, never shell interpolation. Verified by reading the whole
    table back: 9 of 9 fields match what was sent, **0 stripped-escape hits remain**, and
    the live page renders `New Cairo – Fifth Settlement - Egypt` within 20 seconds of the
    write (the revalidate Flow works).
- **The `ar-SA` channel row is also fixed, and it had a second fault.** Row 5 held the
  English "Macrocare website" under `ar-SA` — and the channel had **no `en-US` row at
  all**, so simply overwriting it would have destroyed the English name. Now `ar-SA` =
  `موقع ماكروكير` (the same two words the already-correct rows use: `تطبيق ماكروكير` for
  the app, `موقع هيلثي` for Healsy) and a new `en-US` row carries "Macrocare website".
  **Still open, lower stakes:** `channels_translations` rows 6 and 7 both read
  `'Operation '` with a trailing space, so that channel's Arabic row holds English too.
  It is an internal channel, mapped to NULL in `source_channel_map`, so nothing publishes
  it — worth tidying, not urgent.

## Corebase/Macrocare — invariants from the 2026-09-10 ingest-restart pass

- **`pkill` ON THE NODE PROCESS DOES NOT STOP THE INGEST.** `ingest.mjs` pipes
  the SQL to psql; killing the node parent leaves the psql BACKEND running,
  still holding its locks. Measured: after `pkill -f core/scripts/ingest.mjs`
  reported success and `ps aux | grep '[i]ngest.mjs'` came back empty, pid 16682
  was still executing `INSERT INTO identifiers` eight minutes later — and a
  `CREATE TABLE route_redirects` from a migration sat behind it on a Lock for
  3m09s, with every Directus query queued behind THAT (a pending ACCESS
  EXCLUSIVE blocks everything after it). The table was created the instant the
  backend died. **Stop an ingest by terminating the backend, not the process:**
  `SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE datname='corebase'
  AND query LIKE 'INSERT INTO %' AND now()-xact_start > interval '2 minutes';`
  Same family as the pgrep trap: ask the database, not the process table.
- **THE INGEST READS ITS SQL ONCE, AT START — so an edit lands on the NEXT run,
  and a running job is executing text that may no longer exist on disk.** The
  2h46m run that failed had read the file at 21:16:51 and did not contain the
  `listing_intent_aliases` reference added later; the restart did, and would have
  failed at line 2003 on a table migration 0188 had not yet created. Editing
  during a run is therefore safe, and reasoning about a running job from the
  current file is not.
- **`ON CONFLICT ... DO UPDATE` CANNOT AFFECT A ROW TWICE IN ONE COMMAND, AND
  THAT ABORTS THE WHOLE TRANSACTION.** It cost 2h46m at `provider_specialties`:
  production holds one partner whose specialty list was entered twice — 2,986
  source rows carrying 2,943 distinct (partner, specialty) pairs, each duplicate
  with two different `sort` values (8 and 61, 27 and 80 …). Fixed with
  `DISTINCT ON`, keeping the lower `sort`, **ordered on the integer**: as text
  `'8'` sorts after `'61'`, so a lexical ORDER BY silently keeps the wrong one.
  `DO NOTHING` also stops the error and is wrong — it discards whichever row
  arrives second, chosen by nothing.
  - **`npm run gate:duplicates` (`check-source-duplicates.mjs`) is the pre-flight**,
    now in the build chain beside `gate:sql` and before `ingest`. It finds every
    pair-keyed `DO UPDATE` insert lacking `DISTINCT ON` (23 today), reads which
    collections they consume, and tests those for duplicate source ids and for a
    record carrying two translations in one language. It does not try to infer
    each insert's key expression — those are `md5('x:'||id)`, a slug, a COALESCE
    over an entity lookup — so it checks the shapes that can produce a duplicate
    instead. Detection verified against the three collections that DO carry
    duplicates (`catalog_kinds` 9, `inbox_kinds` 2, `partner_kinds` 2 — none of
    which is read by an unprotected insert).
- **`SET LOCAL work_mem` WAS WRITTEN TWICE AND THE SECOND SILENTLY WON** — 512MB,
  then 256MB eleven lines later, so the comment arguing for 512MB described a
  value never in force. Now one statement.
- **The ingest now logs its own slow statements**: `SET LOCAL
  log_min_duration_statement = '120s'` in the preamble, so after a run
  `docker compose logs postgres | grep 'duration:'` ranks the transaction by cost
  with no instrumentation to keep in step. Added because every optimisation so
  far has been reasoning about which statement *looks* expensive — which is how
  the temp-table rewrite ended up slower than the scan it replaced.
- **COUNTRY IS ALREADY IN THE CORPUS FOR EVERY SOURCE — IT IS A TRANSFORM GAP,
  NOT A SOURCING GAP.** 492,175 of 635,969 postal addresses (77%) carry no
  country, which would make country-awareness silent on three quarters of the
  estate. Measured, all of it is recoverable and none of it needs new crawling:
  - **openstreetmap** — the country is in `source_records.partition`, because OSM
    was fetched PER COUNTRY: 299 Overpass partitions each scoped to one boundary,
    and the ingest already loaded it as `osm_features.iso`. The address insert was
    taking `addr:country` (a tag on ~14% of features) and ignoring the column
    beside it. **One COALESCE closed it — no spatial join, no boundary file, no
    PostGIS.** I first recommended point-in-polygon, which would have been real
    work for an answer the corpus already held. 51 of the 299 are US STATES
    (`US-AK`…`US-WY`) because the US is too large for one Overpass query — those
    are ISO 3166-2, so the country is the part before the hyphen, and writing
    `US-TX` into an ISO-2 CHECK aborts the ingest. **Result, measured after the
    2026-09-10 run: 647,555 of 647,555 addresses carry a country (100%), and
    412,968 of 413,059 published providers (99.98%), up from 17.3%.**
  - **altibbi** — 21,034 with no country, but `region` holds the country NAME in
    Arabic on 100% of rows: السعودية 13,515, الاردن 5,581, فلسطين 1,806, مصر 92,
    لبنان 15, الامارات 7, الكويت 7, سلطنة عمان 4. An 8-entry alias table.
  - **vezeeta** — 16,602 with no country; the country is in the
    **BreadcrumbList**, `/en/doctor/all-specialities/egypt`, on 18,014 records
    and reading `egypt` on every one of them.
  - **This corrects "Gulf coverage is a sourcing gap".** It is not: altibbi alone
    holds ~13,500 Saudi practitioner addresses. It also explains the suspect
    "Saudi Arabia has 3" reading — counting `country='SA'` misses every row whose
    country was parsed into `region`.
  - Migration 0190's `country_name_aliases` handles the 782 name-shaped rows
    (682 "Egypt", 34 ไทย, 30 Thailand, 22 Turkey, 7 UAE, 5 Saudi Arabia…). That
    is the small half of the problem; the 492,175 nulls are the large half.
- **The ~28,000 unmapped Arabic specialty labels are DONE — 98.3%, and the
  reason they were unmapped was not a missing mapping** (2026-09-12). Measured
  over the crawled corpus: 66,337 practitioners, 63,058 state a specialty,
  **61,977 now resolve and 1,081 do not**, via 214 `specialty_aliases` rows
  (0216, 0220). What is left is deliberate and named in 0220: صيدلاني 871
  (pharmacist), `Recreation therapist` 79 and `Wellness Specialist` 62 are job
  titles rather than specialties, and طوارىء 28, الامراض المعدية 14, طب شرعي 7,
  طب سريري 3 are real specialties this taxonomy does not carry — adding one is a
  decision about what the site claims to cover, not a translation. تجميلية 7 is
  genuinely ambiguous between `aesthetic-medicine` and `plastic-surgeries` and
  stays unmapped, because two plausible targets is a guess.
  - **THE TARGETS WERE BEING DELETED ON EVERY INGEST RUN, WHICH IS WHY THE
    COMMONEST TERMS HAD NOTHING TO MAP ONTO.** 0146 created 44 specialties —
    general-practice, internal-medicine, family-medicine, pulmonology,
    rheumatology, anaesthesiology, hematology among them — with names in both
    locales, and its own closing assertion proved they existed. 64 alias rows
    pointed at 43 of them and pointed at nothing. See the section below.
- **`crawled procedures: 0 row(s)` WAS NEVER A FAILURE, AND THIS NOTE SAID IT
  WAS** (corrected 2026-09-13). The counter reads `GET DIAGNOSTICS … ROW_COUNT`
  after an `ON CONFLICT … DO NOTHING`, which **affects no rows when every row
  already exists** — on a re-run of an upsert ingest, 0 is the healthy answer.
  Measured: bookimed publishes **50,655 `MedicalProcedure` nodes, every one with
  a name**, and the kernel holds exactly 50,655 `treatment` entities with a
  crawled slug. Nothing was ever missing.
  - The counter answered "how many rows did this statement change" while its
    message claimed "how many procedures are there". Both counters now report
    **how many are held AND how many are new**, and the procedures one RAISEs if
    none was understood — so the real failure it was mistaken for is now
    actually enforced, and a converged corpus reports converged.
  - The general lesson: `ROW_COUNT` after `DO NOTHING` measures novelty, not
    presence. A NOTICE that reports one and names the other will be believed.

## Corebase — invariants from the 2026-09-12 provenance pass

- **AN ENTITY THIS KERNEL DECLARES ITSELF WAS INDISTINGUISHABLE FROM RUBBISH,
  AND THE INGEST DELETED 44 OF THEM ON EVERY RUN.** The 8e removal sweep deletes
  entities "traced to no source record", scoped to kinds that have SOME traced
  member. A term the kernel declares — a specialty no source publishes — is
  traced to nothing and never will be, so it was swept. Silently: the sweep
  printed one total.
  - **The asymmetry is the dangerous part, because it is not a property of the
    row.** Measured: `specialty` 56 of 56 traced → in the candidate list → all 44
    deleted; `facility_type` 0 of 31 traced → not in the list → all 31 survived.
    The facility types were safe by luck, and one traced facility type would have
    taken the whole vocabulary 0144 and 0147 wrote.
  - **`vocabulary` (0216) is the fix and it is a DECLARATION, not an exemption.**
    75 terms with their names and the reason they exist; `assert_vocabulary()`
    re-asserts them inside the ingest, so a wipe-and-reload restores them. The
    sweep gains one clause that is the other half of its own sentence.
  - **The id prefix is NOT the kind** — 0146 hashed `specialty:<slug>` and 0144
    `facility-type:<slug>`, a hyphen where the kind has an underscore. Curation,
    placements and media cascade from those ids, so `vocabulary.id_prefix` stores
    what the declaring migration used and `id` is generated from it.
  - **They come back as `draft`, not `published`.** Restoring 44 published
    specialties with no members would restore 44 soft 404s; the derived-status
    rule publishes each one when a practitioner is filed under it.
  - **A fake `sources` row would have been the wrong fix.** That table answers
    whether we were allowed to read something and on whose terms — `adapter` is
    directus/json/html and `permission` is somebody else's licence. Writing the
    kernel in as a pretend crawler corrupts the one table that answers that.
- **THE SAME SHAPE COST FIVE PUBLISHED PAGES, ONE KIND OVER.** /about, /faq,
  /app, /join-as-partner and /request-quotation were written straight into
  `pages` by `import-static-pages.mjs`, so nothing traced them and 8e was about
  to delete all five (`page` IS in the candidate list — the privacy policy and
  the terms come from a CMS collection and are traced). **Anything written into
  a typed table by something other than the ingest is invisible to the ingest's
  provenance, and provenance is what the sweep reads.** Fixed properly rather
  than exempted: their copy has a real source (`macrocare-next/locales/*.json`),
  so 0218 declares `macrocare.locales`, the importer now writes `source_records`
  like every other reader, and one `transform_static_pages()` is called by both
  it and the ingest.
- **THE SWEEP NOW PRINTS WHAT IT DELETES, BY KIND AND STATUS.** A total cannot be
  read: five published pages disappearing inside a run that also drops two
  thousand stale draft media rows is "2,005" and looks like housekeeping. A draft
  removed is a source tidying up; a published row removed is a page that was
  being served and now is not.
- **FOUR DERIVED PROJECTIONS WERE REBUILT ONLY BY MIGRATIONS** — `url_path`,
  `route_redirects`, `delivery_mode_redirects` and the concept-status rule — in a
  section whose own comment says they are rebuilt in the ingest "rather than left
  to whoever remembers". A migration runs once. So after any ingest that created
  or renamed anything, a new entity had **no url_path and therefore no address at
  all**, a renamed slug had no redirect and its old url simply 404'd, and every
  concept except `facility_type` kept whatever status it last had. Nothing fails:
  the rows are there, the counts are right, the pages are absent. Now all in
  section 9 in **dependency order** — edges → topic_status → url_paths →
  redirects → entity_text → summaries → field_choices. `entity_text` COPIES each
  entity's status, so deriving status after it caches yesterday's verdict.
  Measured cost: ~27s against a multi-hour ingest.
- **0208 said "three copies of one rule is three things that can drift" and then
  wrote a fourth.** Its generalisation was a one-shot UPDATE in a migration; the
  ingest kept its own `facility_type`-only copy, so on the next run categories,
  conditions and specialties were not re-derived at all. Collapsed into
  `rebuild_topic_status()` (0217) — **after** comparing the two side by side over
  all 31 facility types, where they agreed 31 of 31. That is what made it safe
  rather than hopeful.
- **A WEBSITE IS A CONTACT POINT, AND 0205 WAS WRONG TO ARGUE OTHERWISE.**
  Measured: 204,716 `contact_points` of kind `website` against 21 rows on the
  `providers/branches/doctors.website` column 0205 added, with **zero** overlap —
  and Frontbase renders neither, so the "21 providers publish their own address"
  that migration claimed as a win never reached a visitor. Two gates caught it
  (`gate:offers` A19 "registered nowhere", `gate:constraints` "no declared
  normaliser") and the tempting fix — register the column, declare a normaliser —
  would have turned both green and left the redundancy. 0219 moves the 21,
  refuses to drop the column until every one has arrived, and the ingest now
  carries them so they refresh instead of freezing at whatever a migration once
  read. **The partners selection holds no phone and no email — 0 of 845 — so
  there is no contact detail to drop.**
- **A66 ASSERTED A CONSTRAINT 0197 DELIBERATELY DROPPED.** "One kind per prefix"
  was still true of the gate and false of the kernel: three prefixes carry two
  kinds each (`destinations` = destination + country, `providers` = branch +
  provider, `treatments` = category + treatment) and every one matches the site
  this replaces. **A kind is not a route** — what must never collide is the url,
  which `entity_published_url_path` enforces. Re-pointed, with a negative twin:
  two DRAFTS may share a path, because the index is partial and a staged rename
  needs that. Keeping the old assertion would have forced the route model back to
  a shape production abandoned, which is the more expensive failure because it
  reads as the gate being right.
- **`gate:runnable` was reporting a CTE and two English words as missing
  tables.** `WITH RECURSIVE hop AS (…)` was unmatched by the CTE regex (it allows
  no `RECURSIVE`), and `ON CONFLICT DO UPDATE` is a clause whose UPDATE
  introduces no table — so two lines of prose ("DO UPDATE insert(s) without
  DISTINCT ON", "DO UPDATE would reject") became tables called `insert` and
  `would`. Stripping strings instead would be worse: most of the SQL this gate
  reads lives in template literals.
- **AN ALIAS CAN LOOK CORRECT AND MATCH NOTHING.** `جراحة دماغ  و اعصاب و عمود
  فقري` carries a DOUBLE SPACE in the corpus and the ingest matched
  `a.alias = btrim(...)`. Fixed on both sides rather than by copying the odd
  spelling: aliases are stored whitespace-normalised, a CHECK refuses one that is
  not, and all three places in the ingest that touch a label normalise the same
  way — the link, the exclusion and the report, which must agree or the report
  lists labels that did resolve.
- **TARGET RENDERED NO WAY TO CONTACT ANYONE, AND I NEARLY FILED IT AS THE WRONG
  PROBLEM.** Grepped over all of `src` and `web`: zero occurrences of `tel:`,
  `mailto:`, `wa.me` or `whatsapp`. My first reading was that the 606,359-row
  contact plane was rendered nowhere and that was the drop. It is not — measured
  on production's own highest-earning url (/ar/partners/prof-dr-ashraf-moharram,
  26 landings, 23 enquiries), **all four of its `tel:` links are MACROCARE'S own
  line**, on every page, and it shows no provider's number at all. So the plane
  going unrendered is not a drop; the CHANNEL'S OWN contact details are.
  - Production serves `tel:+201066042282` ×4, `wa.me/201066042282` ×6,
    `mailto:info@macro.care` ×2 and the same number in its JSON-LD. Target served
    none of it, on a funnel where 92% of enquiry traffic arrives from Google onto
    an Arabic provider page and the only remaining way to convert was a form.
  - **The values belong to `channels.operator`, not to the channel and never to a
    component.** Two channels share one operator here. `macrocare-next/src/utils/contact.js`
    is the authoritative source and its own header says why it exists: an advisory
    section once shipped an invented number on a domain Macrocare does not own,
    rendered as a live `tel:` link, so a visitor "dialled a number belonging to a
    stranger and emailed nowhere". Verified against the live site before writing.
  - **WhatsApp is its own `contact_points.kind`, not a link derived from the
    phone.** That a number answers a call and that it answers WhatsApp are two
    facts; assuming the first implies the second sends a patient to a dead chat.
  - **AND THE INGEST DELETED THOSE THREE ROWS ON ITS FIRST RUN.** The contact
    plane is rebuilt DELETE-then-INSERT by design (a number a clinic took down
    must disappear); 0224 had written rows the ingest could not reproduce, so
    the operator went from 4 rows to 1 and the footer's contact block rendered
    empty with every gate green. Fourth instance in one session of a migration
    establishing a fact the ingest overwrites — written by the hand that had
    recorded the first three. Now: the importer writes a `contact_details`
    record from `src/utils/contact.js` (refusing to run if a constant is
    missing), `transform_operator_contacts()` (0230) produces the rows in the
    ingest and the importer alike, and the ingest **refuses a published channel
    whose operator has no phone and no email**.
  - **The contact plane stays withheld and exactly one entity's rows are not.**
    Most of those 606,359 rows are a named practitioner's own telephone number.
    The grant is a plain `_in` on `entity` — the only form Directus applies —
    **derived from `channels.operator` at access time**, never a uuid typed into
    the script. Measured after applying: anonymous `limit=-1` returns **4 rows**,
    all the operator's, and a practitioner's row requested by its own id returns
    **403**.
  - Labels came from production's own `locales/*.json` in all nine
    (`Footer.get_in_touch` is the "اتصل بنا" its footer already shows) — migration,
    not authoring — and live on `languages.ui_labels`, because "Phone" means the
    same on a clinic site and a freight load board.
  - **AND I 500'd EVERY PAGE ON THE WAY.** `model.channels` is a **Map** — every
    other helper in `model.js` uses `.get(key)` — and I wrote `.find()`. It threw
    inside the LAYOUT, so all nine locales and every route returned 500, the
    footer included. `npm run build` compiled it without a murmur and the static
    tests stayed green; the only thing that caught it was fetching a page and
    reading the server log. A build is not a gate, and this is the same shape as
    the `ReferenceError` that once took production down for two days.
  - **A number is always `dir="ltr"`.** On a mirrored page `+201066042282` reads
    as `201066042282+`. Production does this on its own tel: link; it looks like
    nothing and it makes a number undiallable. The floating button uses
    `inset-inline-end`, because a physical direction on an RTL layout is the bug
    that once put a horizontal scrollbar on every Arabic page.

- **A STALE STATS TABLE WAS HIDING 148 UNDECLARED FIELDS.** `gate:corpus` fails
  first on staleness and returns, so while `source_field_stats` sat 57,344
  records behind (built 2026-09-08), everything below that check was unreachable.
  Rebuilt from all 4,889,291 records (1,078s) and the backlog is 148 fields, 57
  of them content-bearing, 3.8M characters. **A gate that short-circuits on a
  precondition reports nothing about what it was built to measure** — and reads
  as one small problem rather than a hundred and forty-eight.
- **A NODE MAY IDENTIFY ITSELF WITH `url` INSTEAD OF `@id`, AND 7,472 FACILITIES
  DID.** Section 4r reads facility nodes at the @graph's top level and required
  `@id`. Measured, altibbi publishes 5,807 Pharmacy, 1,222 Hospital, 432
  DiagnosticLab and 11 MedicalClinic nodes with **zero `@id` between them** and a
  `url` on every one — so all 7,472 were read, hashed, stored and transformed
  into nothing, 7,461 with an address and most with a telephone.
  - `url` is the same KIND of identity, so it is a fallback rather than a second
    scheme and the base/fragment rule is untouched: a url with no fragment is its
    own base. Simulated before committing — alfouad still yields 18 branches from
    10,478 nodes, bookimed still 1,330 clinics from 8,033, altibbi adds 7,472.
    **8,820 facilities, up from 1,348.**
  - I first wrote it as a second branch in 4o and reverted it. **4o reads
    `mainEntity`, 4r reads the top level**, and a parallel branch would have made
    one facility two for every source that already worked.
  - 0225 adds `DiagnosticLab`/`MedicalLaboratory` to the type aliases;
    `laboratory` has been a declared facility type since 0144 with no member.
- **THE REMOVAL SWEEP MET A CONSTRAINT THAT WAS RIGHT, AND THE WHOLE RUN PAID.**
  `claims_subject_fkey` is ON DELETE RESTRICT; four `partners_plans` listings were
  untraced and each carries a price claim; the sweep tried to delete them and
  aborted a two-hour ingest, rolling back all of it.
  - **Nine planes hold RESTRICT on their subject** — claims, attestations,
    decisions, events, observations, party_roles, ledger_groups, messages,
    versions, work_items — because each records WHY something was believed.
    CASCADE would be silent data loss dressed as tidying. The constraint was
    right; the sweep was wrong to meet it head-on.
  - Fixed both ways: the four plans are traced (the real fix), and the sweep now
    removes from its candidate set anything a RESTRICT/NO ACTION child still
    references, **derived from `pg_constraint`** so a tenth plane needs no
    remembering. Probed FROM the candidates (thousands), never from the planes —
    one is 2.77M observations — and all four populated ones are indexed on
    subject. What it keeps is printed, because an entity the source dropped that
    evidence still points at is a reconciliation for a person.
  - Verified in a **rolled-back transaction**, not by a second two-hour run.
- **`gate:sql` MISSED THE TYPO, AND ITS OWN HEADER NAMES THE VARIABLE.** The
  declaration reader matched `DECLARE <name> <type>` and stopped, so
  `DECLARE removed bigint; breakdown text; kept text; n bigint;` was checked for
  `removed` alone — and `n` collided with a `count(*) AS n` eleven lines below.
  **A gate that checks a quarter of the thing reports a clean file.** It now reads
  the whole DECLARE section to BEGIN; the shadow was planted back and watched to
  fail before the pass was believed. (It also checks variables against TABLE
  aliases and this was a COLUMN alias — the `AS name` branch covers both.)
- **`npm run ingest | grep` REPORTS GREP'S EXIT CODE, AND I DID IT AGAIN.** The
  ingest printed "X ingest failed — nothing was committed" and `process.exit(1)`,
  and the task reported **exit 0**, because the pipeline's status is the last
  command's. This note already records it as `| tail`; it cost a wrong reading of
  "the ingest succeeded" for as long as it took to read the output. Redirect to a
  file and echo `$?`, or check `PIPESTATUS`.

- **A SLUG THAT DROPS EVERY ARABIC CHARACTER IS NOT AN ADDRESS, AND 3,908 DOCTORS
  SHARED ONE.** `crawl-dr--en-dr-` names 3,908 DIFFERENT practitioners — altibbi
  publishes them at `/en/dr/أخصائي-أحمد-سامي-نفسي` and the slug is built as
  `regexp_replace(lower(url), '[^a-z0-9]+', '-', 'g')`, which is right for a
  Latin url and total deletion of an Arabic one. All that survives is `-en-dr-`.
  - **Measured across the kernel: 6,890 entities share a slug with another** —
    doctor 6,299 of 66,597 (9.46%), treatment 532 of 51,138, medication 54, and
    one each of service, post, company, provider.
  - **Nothing had ever failed on it, which is the whole problem.**
    `entity_published_slug` is UNIQUE only `WHERE status = 'published'` and every
    colliding row is draft. 50,943 treatments and 66,337 practitioners are held
    back on content; the day a colliding pair publishes, the index refuses. This
    is exactly the architecture that is fine until it is published and then is
    not — and it was invisible because the constraint that would catch it is
    scoped to the state none of them are in.
  - `crawl_slug()` (0227) keeps whatever ASCII the source offers and appends a
    short digest of the source's own identifier. **It does not transliterate** —
    authoring a Latin spelling for أحمد is what this kernel refuses for country
    names and specialty labels — and **it does not put Arabic in the slug**,
    because `as_slug()` is ASCII-only, `url_path` derives from the slug, and a
    second slug alphabet is a second set of rules to keep in step (the
    percent-encoded `/ar/blog/Protect%20Your%20Spine:` url this project had to
    repair came from that kind of divergence).
  - **ALL SIX `ON CONFLICT` CLAUSES HAD TO CHANGE TOO.** Two were `DO NOTHING`
    and three updated only `place` or `manufacturer`, so a new slug rule would
    have reached only rows created after it — and every colliding row already
    exists. A derivation fix that does not converge existing rows fixes nothing.

- **THE INGEST WROTE THE REPAIRED SLUG BACK AS THE BROKEN ONE, EVERY RUN.**
  `Protect Your Spine: Essential Habits…` is a blog post whose slug in
  production's CMS is its own TITLE — spaces and colon. 0197 repaired it; the
  ingest read the raw value again on every run and undid it. **It stayed
  invisible because `rebuild_url_paths()` was only ever called by a MIGRATION**,
  so the row kept a valid url_path written months earlier beside a slug that
  could not produce it, and the two never met. Moving the rebuild into the ingest
  introduced them, and the run died in the projection rather than at the write.
  - All 35 source-slug reads now go through `as_slug()` — **writes AND lookups**.
    A lookup on `lower(slug)` against a column written with `as_slug` silently
    stops matching, which would have made the opportunity-to-listing resolution
    quietly produce nothing. Measured first: `as_slug` nulls no existing slug
    across any production collection and changes ten rows.
  - **14 tables now refuse a slug that cannot be a url segment.** The check asked
    only `slug = lower(slug)`, so a title with a colon was a perfectly acceptable
    slug and became a defect one projection downstream, in a DETAIL line, hours
    into a run. All 1,656,057 existing slugs already pass.
  - **0197 REPAIRED THE SPINE AND LEFT THE LEAF.** `entities.slug` held the
    repaired value and `posts.slug` still held the title — the only row in the
    kernel where a leaf and its spine disagree. The spine TRIGGER copies leaf to
    spine on write, so it was not stale, it was waiting. **A repair applied to
    one of the two tables is not a repair**, and a divergence check across every
    typed table costs one query.

- **THE INGEST WIPED THE SLUG OFF ALL 249 COUNTRIES — THE FIRST RUN SINCE 0197.**
  `countries` carries `id`, `iso`, `status`, `translations` and no slug; 0197
  derived one from the label so `/destinations/egypt` and 17 more would resolve;
  the ingest's `ON CONFLICT … SET slug = EXCLUDED.slug` wrote NULL back. Third
  instance in one session of **a migration establishing a fact the ingest
  overwrites** (vocabulary 0216, the blog slug 0228, now countries). The ingest
  now derives the country slug from the en-US translation — measured to
  reproduce all 18 production urls exactly — and **no slug upsert in that file
  can be erased by a NULL**: `COALESCE(EXCLUDED.slug, <table>.slug)`, 21 of
  them, each checked against its own INSERT target. 0229 restores them in BOTH
  tables (0197 fixed `entities` and left `locations`, the `posts` divergence
  again) and asserts the one-line guard that would have caught it: *a published
  entity of a routed kind has an address*.
- **THE INGEST'S OWN REPORT RAN 52 MINUTES AFTER A 3h57m INGEST HAD COMMITTED,
  AND WAS KILLED.** `e.id::text = l.value #>> '{}'` casts the INDEXED uuid
  column: measured cost **189,638 per probe** (parallel seq scan of 4.6M rows)
  against **8.45** for `e.id = (…)::uuid` (index-only). The SEO clause probes
  once per link per titled translation — 9,003 of them. Fixed with a uuid-shape
  guard. **Killing the report exits the ingest 1 with "the corpus loaded, but the
  report query failed"** — which is true, and the data is committed; don't read
  that exit as a failed ingest. The remaining report is genuinely heavy (~4.8M
  planner units, full scans of the 4.9M-row corpus) and is minutes on a cold
  cache, not hours.
- **THE FOURTH INGEST COMMITTED (3h57m, 2026-09-13) — the first to survive the
  session's changes.** Its report, reproduced from the fixed query: 4,603,968
  entities · parties 1,251,937 (the 7,472 altibbi facilities landed) · 166,280
  offerings · 1,497,209 translations · 4,889,291 source records read. Verified
  directly, not from the report: slug collisions 6,890 → **4** (all genuine
  source duplicates), vocabulary 75 of 75 surviving the sweep, 7 static pages
  intact, 249 of 249 countries addressable after 0229, 18 of 18 production
  country urls resolving.
  - **2,489 LEGACY MEDIA ROWS SURVIVE THE SWEEP BY ORDERING, NOT BY RULE.** The
    report counts them as `UNATTRIBUTED entities of an ingested kind | 2720`.
    `media` gains its first traced member in the PII section (~line 3300,
    `medical_records_files`), which runs AFTER the 8e sweep (~2467) — so at sweep
    time the kind is not a candidate and the imported images are spared. Move
    that fan-out earlier, or trace any media row before 8e, and every legacy
    image is deleted in one statement. This is the `facility_type` shape again
    (0 of 31 traced → safe by luck). **Open item:** the sweep's candidate list
    should be the kinds sections 1–8d PRODUCE, declared, not "kinds with a traced
    member at this instant".
  - The report itself takes **~18 minutes on a cold cache** (~4.8M planner
    units; full scans of the corpus for `yielding nothing`, the SEO clause, and
    two anti-joins over 4.6M entities). Acceptable after a four-hour ingest;
    unacceptable as a thing to run casually. Do not re-run it to "check".
  - `yielding nothing:` lists WHO indicator collections (gho_*), `phone_numbers`
    120, `communities_directus_users` 27, `partners_plans_features` 28 — source
    collections with rows and no fan-out. Pre-existing; the last three are
    junction/lookup tables whose content lands on the parent's rows.
- **`gate:representable` IS A WRITE, NOT A READ — IT LOCKS `entity_text` FOR
  TEN MINUTES.** It proves the projections are current by REBUILDING them into a
  `_before` snapshot and comparing, and `rebuild_entity_text()` TRUNCATEs, which
  takes ACCESS EXCLUSIVE. Measured 2026-09-13: ten Directus queries on
  `entity_text` sat on `Lock` behind it and every Frontbase page fetch timed out
  — the render check I ran "alongside the gates, it's only seven requests" was
  void, and looked exactly like a hang in the renderer I had just changed.
  Nothing that renders a page or sweeps urls may overlap this gate. Wait on the
  database fact — `pg_stat_activity` showing no `CREATE TEMP TABLE _before` and
  no `Lock` waiters — not on the gate's process.
- **THE `Organization` NODE NOW RENDERS ON EVERY PAGE SHAPE, AND THE FIRST
  VERSION WOULD HAVE 500'D TWO OF THEM.** Production emits `Organization` with
  `telephone` sitewide; target emitted it on the home shell alone, so the
  provider pages — nine of the ten enquiry-producing urls — told an answer engine
  nothing about who runs the site. One `organizationNode()` now feeds the home,
  index and detail graphs. Its first draft took `channel` as a parameter, and
  `channel` is a local of the home branch alone — a `ReferenceError` at render
  on every index and detail page, which `next build` compiled without a word.
  Caught by reading the scope before building, not by any gate. The helper
  resolves the channel itself now. Rendered and read on seven shapes (home,
  index, detail, page; en and ar): 200 each, one Organization node each,
  `tel=+201066042282 email=info@macro.care`.
- **THE SITEMAP INDEX: 43s COLD → 1.2s, FROM A FILE BEHIND A CORPUS STAMP.** The
  index needs the chunk count and nothing else; a cold process re-read the whole
  published corpus to get it, because **Next's fetch cache caps an item at 2MB**
  and a 25,000-row entities page is several times that — so those fetches were
  never cached and the 0.018s warm figure was a module-level promise that dies
  with the process. The enumeration is now written to `.next/cache/sitemap-
  entries.json` (109MB) beside a stamp — count of published addressable entities
  + newest `updated_at`, two aggregate reads — and expires after six hours, the
  window the response headers already promise. Measured across two fresh
  processes, cache deleted first: build+write **71.9s** (under a gate's IO;
  43s quiet), then the index in **1.22s** and a 40,000-url chunk in **0.25s**.
  Kernel-side materialisation remains the deeper fix.
- **`gate:representable` NOW SETS `temp_buffers`/`work_mem`, AND THE NUMBER IS
  WRITTEN BESIDE IT** (closed 2026-09-13). A first attempt was reverted as
  unmeasured: its one timing (2,512s) was taken beside the corpus gate and a
  comparison query. Measured properly — alone, quiet database, one run each:
  **1,448s without, 1,136s with** (−21%). Kept, with both figures in the script.
  Measure, never assert — a plausible speedup with a confident comment and no
  number is the kind of note that gets believed.
- **THE CORPUS GATE'S BACKLOG: 154 → 71 → 2 → 0 (green, 2026-09-13).** 0233 declares
  the PII and landmark planes, 0234 every junction by the INSERT it actually feeds
  (nineteen carried, one — `partners_catalog_files` — a named gap), 0235 the last
  field. The gate's kind-side and source-side checks read `target_attribute` two
  ways and are reconciled by one line; its stale-exemption check caught an
  exemption written for a field that does not exist. **43 of 43 source fields
  have a home; 15,939,481 characters carried.** Earlier state of this bullet: 0231/0232 declared what the new
  reads carry (altibbi facilities, the operator's contacts, blog-category copy,
  partner plans); Directus bookkeeping columns (`id`, `sort`, audit stamps,
  `status`) are exempted **by rule** the way schema.org plumbing is — 42 of the
  122 were exactly these — while a junction's `*_id` is deliberately NOT: it is
  the relationship itself, carried by a declared relation or a real gap.
  - **The kind-side check credits a declaration only if its `target_attribute`
    is a bare `kind_fields` column**; `translations.brief` never matches while
    `brief` would, and the source-side check reads the same rows and does not
    care. 31 existing `translations.*` declarations are affected. That is why
    `category.headline` still reads "nowhere to put this" after 0232 declared
    it — a gate inconsistency, not a missing home.
- **I CHANGED THE CORPUS IN THE MIDDLE OF A PARITY SWEEP AGAIN**, having already
  done it once this session and written it down. `import-static-pages.mjs` calls
  `rebuild_entity_text()`, which TRUNCATEs and rebuilds 1.9M rows; run while
  `production-parity` was sweeping, it reported whole route shapes as **24 of 24
  GONE** — areas, at-home, destinations, diagnostics, services, specialties. The
  site was fine throughout: every one of those urls returned 200 when asked
  directly. **A sweep is a measurement, and writing to what it measures voids it**
  — so does anything else heavy sharing the database.
  - Re-run on a quiet corpus: 480/489 (98.16%), the 9 failures all 500s on the
    facet shape. Re-probed one at a time they were **308s**, which the gate
    accepts. At `PARITY_CONCURRENCY=8`: **489 of 489, 100.00%**. The test's own
    advice — "a 500 under load is not a missing page" — was right both times, and
    the concurrency IS part of the measurement.
- **THE THREE CONVERSION PAGES NOW CARRY THEIR SECTIONS, AND THE FIRST REFUSAL WAS
  HALF WRONG.** 0218 argued that "choosing which of fifty-one UI labels are
  sentences is authoring, not migration" and emitted the hero subtitle alone.
  Measured, production serves **5,117 visible characters** on /en/join-as-partner
  across five sections and 2,723 on /en/app; target served about two hundred.
  - The argument missed that **the pairing is declared by the source**:
    `GlobalExposure` / `GlobalExposureDesc`, `FAQ1Question` / `FAQ1Answer`. The
    key names say which string is a heading and which is its body, so assembling
    them reads a structure that is already there. Pouring them into prose would
    have been authoring; this is not. Bodies now 1,974 and 1,300 characters in
    en, 1,763 and 1,090 in ar, all nine locales.
  - **Two things are deliberately NOT carried.** The three testimonials
    ("— Dr. Samir, Medical Director") are quoted claims attributed to named
    people with no surname, no organisation and nothing in the corpus to tie them
    to; and /app's counters (10,500+, 300+, 200+, 50+) are unattributed figures
    about patients and partners. This codebase's history is a list of exactly
    that being removed — fake partners, invented savings, fake ratings — and
    republishing them because the old site does would launder marketing copy into
    a system whose whole claim is that it can say why it believes a thing.
  - Headings start at `h2` inside a body because the page title is the `h1`.
    Production's own outline on these pages skips 1→3 and repeats the h1 as an
    h2; that is recorded as a defect and is not copied.

## Target Macrocare — the no-drop pass of 2026-09-13 (labels, breadcrumbs, the form)

- **THE DECLARED-CANDIDATE SWEEP FOUND 199 ENTITIES THE INGEST WRITES AND NEVER
  TRACED.** 8e's candidate list is now `mappings.target_kind` (declared) instead of
  "kinds with a traced member at this instant" (order-dependent). Proving it in a
  rolled-back transaction listed 199 deletions — 126 party roles, 38 relatives, 12
  companies (**9 published**), 12 offerings, 8 conditions, 3 services — **every one
  stamped with the previous ingest's own timestamp**. The "rest of production" block
  (lines ~3600–4400) writes eight declared kinds from nine collections and traced only
  the blog categories, so the sweep would have deleted the ingest's own output each
  run and the block rebuilt it three thousand lines later, minus whatever had
  cascaded. Under the OLD inferred list most were candidates too (`party_role` had 608
  traced members), so this is what declaring the list made visible, not a cost of it.
  Fixed with a fan-out after the block's last insert — **one SELECT per collection,
  never a CASE over all of them: a cast in an unmatched branch still runs, and an
  integer id cast to uuid aborts the run** — plus an assertion that each collection
  with records produced and traced something. Re-run in a rollback: 199 → 0.
  **The way to find the block that forgot to fan out is to run 8e in `BEGIN … ROLLBACK`
  against the committed corpus (71s) and read the breakdown**, not to wait for a
  four-hour run to print it.
- **`gate:constraints` HAD BEEN RED SINCE 0228, AND A NOTE SAID IT WAS FIXED.** The
  session summary recorded "NORMALISER entries added"; the file had no diff against
  HEAD and the gate listed 14 slug columns with no declared normaliser. **A note that a
  gate was fixed is not the gate passing — run the gate.** Declared now (`as_slug` or
  `crawl_slug`, the gate accepts a list). Eleven inserts built a slug by hand from a
  code or a CMS field; measured, `as_slug` is identity on every existing row **except
  LOINC (109,325) and NDC (135,164), whose `_` was a second slug alphabet the CHECK
  permitted and nothing else used** — they converge on the next run, all drafts.
- **THE BREADCRUMB PARENT WAS THE FIRST THING THE ENTITY POINTED AT.** Hassan read it
  off the mobile check: `الرئيسية / طبيب / إعادة بناء الكتف / أ.د أشرف محرم` — a
  TREATMENT as the doctor's parent, visibly and as BreadcrumbList, on the highest-
  earning page; the treatment page put a HOSPITAL between itself and Home where
  production puts the category. The kernel already declared the answer
  (`kinds.url_parent`: treatment → category, branch → provider, none for a doctor)
  and Frontbase loaded it as `route_parent` and read it nowhere. One `find` on the
  declared parent kind replaced "first outbound group with an addressable type".
- **EVERY INDEX WAS HEADED BY THE SINGULAR** — `<h1>طبيب</h1>` over a page of doctors,
  "Provider & Branch" over /providers — because the kernel held one label per kind.
  0236: `kinds.plural` (+ translations; nine locales where production's locale files
  carry the word, en + ar otherwise) and `channels.labels -> section.<prefix>` for the
  channel's own voice ("Medical Network" is no kind's plural; a prefix mounting two
  kinds would otherwise read "Countries & Destinations"). `sectionLabel()` is the one
  function behind the index heading, the section crumb, the home nav and the metadata
  title. `<title>` was already right on all of them (curated `route_seo`), which is
  why nothing had noticed the `<h1>`.
- **THE ENQUIRY FORM UNDER THE HIGHEST-EARNING SHAPE WAS UNSUBMITTABLE IN PRACTICE.**
  Read off the rendered Arabic page: "Request type *, Email, Message, **State \***,
  First name, Last name, Phone, UTM" — English labels on an Arabic page; a REQUIRED
  free-text box for the workflow state only the kernel may set (empty → cannot submit;
  anything → ignored by the route); a text box for a field with four declared choices
  (typing "quotation" earned HTTP 400); four-row textareas for a first name, an email
  and a phone (the `email`/`tel` input types two lines below were unreachable); a
  hidden analytics column offered as a question; a hardcoded English privacy sentence;
  heading "Request". **The API was right about all of it, and the intake test posts
  JSON to the API — so the form itself had never been filled in by anything.** Kernel
  half in 0237 (nine-locale field labels from production, `kind_field_choices.label`,
  `ui_labels.privacy_note`, the channel's `form.request` heading "Request a
  Quotation"); renderer half in `SubmissionForm` (server-owned set matches the route's,
  hidden skipped, `<select>` for choices, prose only for `rich_text` or a column whose
  name says message/notes/description, `autocomplete`/`inputmode` set). **Render the
  form and read its fields; a JSON test cannot see a `<textarea>` where an `<input
  type="tel">` belongs.**
- **jsonb `||` IS SHALLOW.** 0237 wrote `labels || '{"ar-SA": {"form.request": …}}'` and
  every locale object became that one key — the four section names 0236 had written
  were gone, and 0237's assertion checked only the key it had added. Seen on the
  rebuilt renderer as "الفئات & العلاجات" over /ar/treatments with the form heading
  resolving fine. 0238 merges **per locale** (`(labels -> locale) || additions`) and
  asserts on the UNION of every key any migration declared.
- **NEXT'S FETCH CACHE SURVIVES A RESTART.** `web/.next/cache/fetch-cache` persists on
  disk; the model is fetched with `revalidate: 60`, so after a restart the first /ar/
  treatments render replayed the pre-0238 channel row while /ar/providers (fetched a
  moment later) was fresh — two headings from two versions of one row, on one server.
  **A restart is not a cache flush.** `rm -rf web/.next/cache/fetch-cache` when a data
  fix must be visible now, and read a heading twice before calling it stale or fixed.
- **`curl` WITHOUT `-g` EXITS 3 ON A `filter[kind][_eq]=` URL AND PRINTS NOTHING.** A
  retry loop read an empty `%{http_code}` thirty times and looked exactly like Directus
  not answering after its restart. The note under Backend already says `-sg`; it
  happened anyway. Brackets in a URL ⇒ `-g`, every time.
- **THE HOME PAGE'S FIRST HEADING WAS THE REGISTRY NAME.** `<h1>Macrocare website</h1>`
  on /ar under a correctly translated `<title>`, section headings rendered from slot
  KEYS ("featured providers"), the WebSite node named in English. 0239 carries
  production's hero copy as the channel's `home.heading` (nine locales); 0240 adds
  `channel_slots.name_translations` (production's `Home.*` keys) and
  `channels.name_translations` (production's own `channels_translations` rows —
  "موقع ماكروكير", "تطبيق ماكروكير"). Production's Arabic file leaves its destinations
  heading in English; that defect was not copied.
- **`embedHtml` NOW RE-BASES THE WHOLE OUTLINE, NOT JUST THE H1.** A body authored in
  h3s (the highest-earning provider page) rendered h1 → h3 → h3 → h2, a skipped level
  for a screen reader and a search engine; production has the same defect. The
  fragment's top level becomes one below where it is embedded and every level moves
  with it, structure kept, nothing lifted above the embedding, nothing past h6.
- **THE BROWSER PANE'S SCREENSHOT AFTER `scroll_to` SHOWS THE TOP OF THE PAGE.** Two
  screenshots in a row — one "blank below the fold", one unchanged after scrolling to
  the form — while `elementFromPoint` probes at the same coordinates returned
  paragraphs and the form. For anything below the first viewport, read the DOM
  (`innerText`, `elementFromPoint`, form fields) and treat the screenshot as the
  above-the-fold view only.

- **THE COUNTRY PAGE'S COST WAS THE QUEUE, NOT THE QUERIES.** Profiled with Directus's
  own request log: the Turkey page issued ~300 requests per render, none over 40ms warm,
  every one awaited before the next was asked for — ten `for … i += 100` loops in
  `src/data.js`, one slice at a time. Three changes, each measured on a cold Next cache
  with Postgres warm: (1) `inSlices()` runs slices six at a time and returns them IN
  SLICE ORDER, so every Map is built in the original order and hop-2 of the facet walk,
  which mutates while it reads, behaves exactly as before; (2) the slice is 200 ids, not
  100 — 36 bytes an id puts 200 at 7.5 KB against the 16.1 KB that earned a 431; (3) the
  per-render client memoises identical URLs — Turkey's whole inbound edge set was fetched
  six times per render at 330–540ms each, from three call sites, and Next's own fetch
  memo skips any request carrying an AbortSignal, which all of these do. **Memo is
  opt-in and only `getClient` (a per-request React cache) turns it on**; a long-lived
  client that writes and re-reads must not. Turkey 7.0s → 6.0s → 3.3s; the Egypt
  cross-cut 3.1s → 1.1s; the providers index 3.3s → 0.5s; warm 0.2s. `get` hands each
  caller its own copy of the rows so two helpers sorting one array in place cannot read
  as data.

## Target Macrocare — the completeness audit of 2026-09-14 ("it seems incomplete")

Hassan ran Frontbase and called it incomplete. Measured rather than argued: one script
fetched 22 matching page pairs (production vs target, curl on both sides — Cloudflare
refuses Python's urllib and returned status 0 for every production page on the first
run, which read as "production is down") and diffed text length, links, images, forms,
JSON-LD types, hreflang, og:image, contact links, prices, FAQ, search box, footer links
and the h2 outline. The gaps, in the order they were closed:

- **The footer.** Production 21 links, target 10. Now every section the channel
  publishes (`prefixesFor` + `sectionLabel`, so footer and heading agree), the root
  pages, the contact block, six social profiles and two app-store listings. **The
  profiles and store links are contact points of kind `social` and `app` (0241)**, read
  by the importer from production's own `socialLinks.js` and `config.js` into the
  `contact_details` record — a url compiled into a component is the defect the contact
  module upstream exists to stop. The platform label comes from the url's host
  (`platformOf`), so a closed profile disappears and a new network needs no code.
- **The Organization node** was `Organization` with a phone. It is now the operator's
  own kind's `schema_type` (`MedicalOrganization` here, nothing compiled in), carries
  `sameAs` from the profiles — the signal an answer engine uses to tie the site to the
  entity it already knows — and `logo` from the operator's media.
- **og:image was absent on the home, every index and every cross-cut** (production has
  one on each). Fallback is the operator's logo; a cross-cut takes its subject's
  picture first.
- **The cross-cut `<title>` was English in every locale**: `"${subject} in ${facet}"`
  — "إعادة بناء الكتف in القاهرة". It uses the same `facet_heading` template as the h1.
- **"Quick Summary", FAQ and sections on the home and indexes.** Production carries a
  summary paragraph on its home and every index, four questions on the home, a
  four-step "how it works" and a three-point pricing statement — channel voice from its
  locale files. `route_seo` gained `summary`, `faq` and `sections` (0243) beside the
  curated title it already held, in nine locales; the renderer shows them on the route
  and emits FAQPage from the same array.
- **FAQPage WITHOUT A VISIBLE FAQ.** The detail page emitted FAQPage JSON-LD and
  rendered no questions — structured data for content a visitor cannot see, which the
  guidelines refuse. One `Faq` component now renders the same list the node is built
  from, on home, index, detail and cross-cut pages, as `<details>` with the question an
  `<h3>` so it stays in the outline and works with no script.
- **Production's 47 FAQ templates are channel labels (0245) with NEUTRAL keys and
  placeholders.** The words name the operator, so they are channel voice, not
  language chrome; the renderer picks a template by the entity's NATURE — concept,
  party, place — and passes `{name}`, `{count}`, `{price}`, `{places}`. The first draft
  kept production's `{treatment}`/`{provider}` placeholders and the neutrality gate
  refused six lines of executable code for it. A question whose inputs are missing is
  not asked, which is production's own rule and the reason its answers can be quoted.
- **"WHERE" LOST ITS SOURCE WHEN THE BREADCRUMB PARENT WAS FIXED.** The FAQ's
  where-question read `parent`, which had been "first outbound addressable item" (a
  treatment, for a doctor) and became the declared url parent (nothing, for a doctor;
  a category, for a treatment). Neither is a place. It now finds the first related
  entity whose kind's `nature` is `place`.
- **A PLACE PAGE LISTED NO TREATMENTS, and production leads with them** ("Treatments,
  tests and services in Cairo": 7 prices on its city page, 138 on its country page).
  `facetsFor` walks OUTBOUND edges, and a join points AT the party that offers: from a
  city's providers no outbound hop reaches a treatment. `offeredHere()` reads the
  join's own table — found by its shape (nature `agreement`, two relations), its keys by
  which kind they point at, its price by the attribute whose unit is a currency — and
  groups distinct parties per resource with the lowest real price. Two traps on the
  way: **the offering's relations target the supertype TABLES (`parties`, `resources`),
  not kind keys**, so the party side is matched by nature and its plural; and **Cairo's
  direct neighbours are branches and areas while 3,057 of 3,068 offers sit on providers
  and doctors** one hop further — so the reading takes the parties `facetsFor` has just
  reached as well. It is asked only for a place or a concept with no offers of its own;
  asked for a treatment it listed the other treatments its providers offer under a
  cross-cut url that means "X in Y" and does not.
  - **AND THE DISTRICTS.** With the reached parties added, Cairo still listed only
    medication, device and service offers: its 186 branches' providers hold those 36,
    while the 3,057 treatment offers sit on providers and doctors whose place is a
    DISTRICT inside Cairo, and a country's two levels down. `placeDescendants()` walks
    inbound over place-natured kinds (depth 2, bounded) and `partiesLocatedIn()` takes
    the parties located there — **asked of the server by `source_kind`, never
    filtered after the fact: reading every inbound edge of Turkey's places to keep
    the parties among them cost that page 38 seconds; bounded and filtered, 8.6s cold,
    Egypt 1.7s, Cairo 1.3s, Istanbul 0.8s.** Cairo now lists 40 treatments (38 with a
    lowest price) and 27 diagnostics; Egypt 40 and 28.
- **A blog post pointed at nothing.** `posts` had no relation at all and
  `entity_edges` held zero edges from a post, because `blogs.category` was never in
  the blogs read selection — invisible to the whole kernel — while the nine
  categories themselves were carried (8/13). 0246 adds `posts.category`, declares
  `post_category`, registers the field and widens the read selection; the posts insert
  carries it with COALESCE. It fills on the next read + ingest (or the one-shot
  statement in the migration's footer).
- **The cross-cut page** published an ItemList and nothing else. It now carries
  BreadcrumbList, the Organization, and the channel's cross-cut questions (cost, who,
  how to book) from the page's own numbers — the shape that is 72% of production's
  sitemap.
- **Sitewide `video: True` in the audit was the YouTube link in the footer**, not a
  player; and production's 10 blog "images" are related-article cards. Read a diff for
  what it measured before calling it a gap.

- **NINETY UPSERTS REWROTE EVERY ROW ON EVERY RUN, and that is most of the four
  hours.** Found while watching the fifth ingest sit for over an hour on the WHO
  observations statement — a 2.77M-row `ON CONFLICT DO UPDATE` whose values had not
  changed since the last read. Ninety of the file's ninety-eight `DO UPDATE` clauses
  had no `WHERE`: five over 413k providers, three over 169k medications, twenty over
  the 1.5M translation rows, each rewrite firing the spine trigger and maintaining
  every index. Every one now ends `WHERE (t.a, t.b) IS DISTINCT FROM (<the SET
  expressions>)` — generated from each statement's own SET list, so the types match
  by construction, with `now()` assignments excluded so an unchanged value keeps its
  date. The topics upsert had done this since 0197 ("skipped when it would change
  nothing"); the rule is now the file's. Verified by the four static gates; the next
  run is the measurement, and a converged corpus should cost these statements a read.
  **Side effect to know:** `ALTER SYSTEM SET log_min_duration_statement = '300ms'`,
  set to profile a page, logged every Directus query and rotated the previous
  ingest's durations out of the container log within an hour. Reset.

- **THE FIFTH INGEST DIED AT SIX HOURS IN THE SWEEP I HAD JUST PROVEN, AND THE
  PROOF HAD TESTED THE WRONG ORDER.** `update or delete on table "parties" violates
  foreign key constraint "attestations_authority_fkey"` — the sweep was deleting a
  published patient who is the authority of three claim attestations. Two defects,
  one cause each:
  - **8d opens with `TRUNCATE source_record_entities`.** So at 8e only sections 1–8d
    have traced anything; every patient, request, document, party role, company,
    offering and blog category — traced by sections that come AFTER 8e — is "traced to
    nothing" at that moment on every run. Under the inferred candidate list those kinds
    had no traced member then and fell out by accident; under the declared list
    (`mappings.target_kind`) they were all candidates. **My rolled-back proof ran the
    fan-out first and the sweep second, which is the order the file does not have.** A
    proof of a block has to reproduce the block's position, not just its text. The
    sweep now runs ONCE, after the last fan-out and before the read-model rebuilds —
    the only honest moment to ask "what does nothing trace?".
  - **The RESTRICT guard read `confrelid = 'entities'` alone.** `attestations.authority`
    references `parties`, whose ids cascade from entities, so it refuses the same delete
    and was invisible to the guard. Twenty-seven RESTRICT keys point at parties,
    resources, observations, requests and their kin. The guard now walks the CASCADE
    chain from `entities` recursively (`WITH RECURSIVE cascading(rel)`), which also
    taught `gate:runnable` that a CTE may declare a column list.
  - Cost: six hours, nothing committed (correct), a rerun. The rerun carries the ninety
    no-op guards, so a converged corpus should show what they are worth.

- **THE SIXTH INGEST DIED AT 148 MINUTES ON A COLUMN A MIGRATION HAD NOT YET
  CREATED.** `column "category" of relation "posts" does not exist` — 0246 was
  written and the ingest launched before it was applied. The SQL is read once at
  start, so the running text referenced a column the disk knew about and the
  database did not. Apply migrations, restart Directus (the schema cache; 27–61s),
  THEN launch. Both failures rolled back cleanly; the corpus stayed the fourth
  ingest's.
- **RE-READING `blogs` NEEDS THE PRODUCTION TOKEN, AND WITHOUT IT THE READ IS
  REFUSED, NOT SMALLER.** `read-source.mjs macrocare.directus --only blogs` 403'd
  on `date_created` anonymously; the field is in the selection because the kernel
  carries it, and one forbidden field rejects the whole query (the rule under
  Backend). `DIRECTUS_SOURCE_TOKEN` from the Keychain (`security
  find-generic-password -s macrocare-directus -w`, never printed) — 242 read, 241
  with a category. The importer, the access plane and gate:app all ran green
  after 0241–0246; the operator's contact plane now reads `app 2, email 1, phone 1,
  social 6, website 1, whatsapp 1` anonymously and nothing else.

- **THE HERO SEARCH BOX IS A ROUTE, NOT A WIDGET.** Production's home has exactly
  one input; its submit sends the visitor to `/treatments?search=` and its live
  suggestions fan out across five collections only in a script. Target now has a
  fifth route shape, `/{locale}/search?q=`, that asks EVERY section the same
  question its own index answers (`searchAcross` = `listEntities` with `search`,
  per prefix, bounded concurrency), renders `noindex, follow` with a
  SearchResultsPage node, and links "View all · {section}" into the section's index
  under the same term. The home's WebSite node declares it as a SearchAction;
  `?search=` is accepted on every index as production's own parameter; the JSON
  API serves it at `/api/v1/search?q=`. Measured: 1.5s warm, 4 sections / 14 cards
  for "hospital"; the first cold hit under ingest load took 23.8s, and the raw
  section queries are 0.7s + 0.24s — `entity_text_trgm` (gin on `lower(text)`)
  already exists, so this was caches, not the query. **A per-section total beats one
  merged window**: 413,059 providers would drown four matching posts, and the
  number a visitor wants is "how many here".
- **"MORE IN {PARENT}" — production's `relatedInCategory` — IS A NEUTRAL SIBLING
  READ.** Entities of the subject's kind that share one of its outbound edges: the
  kind's declared url parent first, else the first single-target relation whose far
  end is not a PLACE ("more in Maadi" from a clinic would be the district's own
  page repeated, unranked). Read by `(target, relation, source_kind)` from the edge
  projection, then re-read from the spine sorted by `assurance_rank` so a verified
  sibling outranks a map record. Rendered on every detail page (`more-in`) and on
  the API as `more_in`; "More in Specialized Pediatric Care" lists 8 on
  /en/treatments/neonatal-care, `المزيد في رعاية الاطفال` on /ar. A post gets it the
  moment its category edge exists (0246, fills on ingest 7).
- **0247's labels are production's words, and where a label is missing the page
  degrades to a name, never to a key.** `related_in`/`view_all` are language chrome;
  `home.search_placeholder` is channel voice because it names what the channel
  publishes. Two of nine `related_in` strings (ru, tr) named the category inside the
  phrase and were minimally generalised; the rest are verbatim. Before the migration
  landed the page rendered `view_all` as link text — every `t()` of a new key now has
  a fallback that reads.
- **The providers index leads with vouched-for rows** (`-assurance_rank,label,id`,
  Frontbase 917bb52), verified against Directus before the ingest: the 90 verified
  providers first, map records after.

- **THE HOME CARDS NOW CARRY THE LOWEST REAL PRICE.** Production shows six "from
  $X" on its home; target's showed none because a placement is the thing offered
  and the price lives on the join. `offersFor` is `offeredHere` read from the
  offered side — join found by shape, the candidate side by kind or nature, money
  by unit — and the card renders it through the `quantity` a provider's offer
  already uses. Twelve prices on /en and /ar; a treatment nobody prices stays "on
  request", never zero.
- **STRIPPING TAGS IS NOT EXTRACTING TEXT.** `briefOf` removed the tags and left
  the ENTITIES, so the Arabic brief for Dubai — authored as `&nbsp;دبي &ndash;` —
  rendered "&amp;nbsp;دبي &amp;ndash;" on a home card after React escaped it again.
  Seen only because the price check printed the card spans; no gate looked at a
  brief's characters. `plainText()` decodes the named entities an editor's toolbar
  produces plus the numeric forms (briefs, ledes, meta descriptions), and the render
  test fails on any `&amp;nbsp;`-shaped leak on the home or the destinations index.
  Anything it does not know is left as written rather than guessed at.

- **THE TREATMENT PAGES PUBLISHED THE ONE-LINE BRIEF AND NOTHING ELSE, AND THE
  KERNEL HAD ASKED FOR NOTHING ELSE.** Production's shoulder-reconstruction page:
  17,013 visible characters; target's 7,319, and the difference is not rendering.
  `catalog_translations` on production has FOUR prose fields — `brief`,
  `description`, `symptoms_and_causes`, `diagnosis_and_treatment` — and
  `source_collections.read_selection` for catalog asked for `name` and `brief`. The
  ingest maps `t->>'description'` to `overview` and has done so on every run; the
  payload never held the key, so `overview` is NULL on all 273 catalogue rows in
  every locale, and the two clinical fields were not modelled at all. **This is the
  read-selection trap already written down under "what the corpus was missing", one
  level deeper: `gate:source-fields` compared the selection with the PARENT
  collection's fields and never looked inside `translations`**, so `catalog` read as
  "8 selected of 22" with the omissions all bookkeeping. It now checks the
  translations collection too and lists translated prose FIRST — its own cut at
  fourteen had hidden exactly these three behind "… 2 more". Same check found
  `categories.translations.brief` (every category lede NULL for the same reason) and
  `blogs.translations.image` (a per-locale hero; not carried, the media plane is
  per-entity). 0248: selection widened, two clinical columns + fields on treatment
  and diagnostic with production's nine-locale labels, nine mapping declarations,
  the three upserts carry them; a SERVICE merges the three into Overview, as
  production's own CatalogItemPage does ("Yoga retreats are not associated with
  specific medical symptoms" — an author writing around the wrong label). Lands
  with the next `catalog` read + the upserts; nothing is backfilled from the current
  corpus because the current corpus does not hold it.

- **"FOR" WAS THE HEADING OVER SIXTY TREATMENTS ON THE HIGHEST-EARNING PAGE.**
  `bridgedRelations` grouped a party's offers by the join's outbound relation and
  headed the group with that relation's forward label — `offering_of.label = 'For'`
  (an offering is FOR a resource), a preposition, read off the doctor and hospital
  pages beside production's "Treatments at {name}". One group per far KIND now, headed
  by the kind's plural (0236): "Treatments | Diagnostics | Doctors" on a hospital,
  "Providers | Doctors" on a procedure, `العلاجات` on the Arabic doctor page; the
  relation's label is the fallback for a kind with no plural. Neither the relation's
  label nor the kernel changed — the heading was asking the wrong object for its name.
- **A SIBLING ANCHOR IS THE URL PARENT OR A PARTY, NEVER A CLASSIFICATION.** The first
  rule ("first single-target relation that is not a place") put "More in Hospital"
  over a list of other hospitals on every hospital page — its facility type. True, and
  not a heading a reader wants; a party anchor reads as a container ("More in Al Mehwar
  Hospital" on a doctor = the other doctors there).
- **A RESTART IS NOT A MEASUREMENT EITHER.** The audit re-run read `quotation: tgt 0`
  at the second the 3399 server was being restarted under it. Same family as the
  sweep voided by `import-static-pages`: anything that changes what is being measured,
  including the server, voids the reading.

- **THE PROVIDERS INDEX OPENED WITH TWENTY-FOUR PHARMACY BRANCHES.** Ranked by
  assurance and then by label, /providers led with El Ezaby branches — 474 verified
  `branch` rows whose labels begin with a comma or a digit sort ahead of every
  hospital — two of them with a picture. Production lists ROOT partners
  (`filter[parent][_null]=true`) and reaches a branch through its parent. Being LISTED
  on a section's index is a third fact beside `has_page` and `url_prefix`:
  `kinds.listed` (0249), false for branch, read by the resolver for the index route
  alone (`mounted` keeps every kind for the section's label); a branch keeps its page,
  url, sitemap entry and its place in its provider's Branches group. **Frontbase now
  reads the registry with `fields=*`** — Directus refuses the whole query for one
  unknown field, so an enumerated list made "apply the migration" and "deploy the
  renderer" one step in the wrong order.
- **A PLACE PAGE OPENS WITH ITS OWN NETWORK.** Production's city page leads with the
  hospitals and doctors it works with there (68 images on Cairo); target reached them
  as text links through the district cross-cuts (2 images). A country's inbound edges
  are every map record that names it, so the set is read from the OTHER side:
  `vouchedPartiesIn` takes the operator's vouched-for parties (`assurance_rank >= 1`,
  a few hundred rows, one read), their place edges, and the intersection with the
  place's own descendants — exact, bounded, ranked, twelve per kind, listed kinds only.
  Cairo 25 cards with pictures, Egypt 30, Istanbul 12. **A single ranked window
  filled with the first kind alphabetically and the doctors never reached the page**;
  the limit is per kind.
- **AN OFFERED CROSS-CUT GROUP IS COMMERCIAL CONTENT, NOT A FACET LIST.** Production's
  Egypt page lists all 139 priced items; the facet nav's cap of forty showed sixty
  here across two kinds. Offered groups are marked and capped at 160: Egypt lists 134.

- **STRUCTURE THAT IS ALREADY ON THE PAGE CAN BE DECLARED WITHOUT KNOWING THE
  PAGE.** Production emits FAQPage on /faq and MobileApplication on /app; target
  emitted WebPage on both, and naming those two slugs in the renderer would have
  been the vertical compiled in. Both are read off the body instead: a heading that
  ends in `?`/`؟` followed by prose is a question-and-answer pair (the FAQ page is
  sixteen of them), and a body that links to the operator's store listings (contact
  plane, kind `app`) is about the app. The importer now puts production's own store
  buttons into the app page body — the page about the app had no way to get the app;
  the links sat in the footer alone — which is also what makes the node fire.
- **A SMALL SECTION IS ONE PAGE.** Production shows all 54 specialties on its hub;
  paginating at 24 put thirty of them a click further from every page that links
  the hub. A section of at most sixty rows is listed whole (the first read's total
  decides, no second read); /en/specialties 56 cards and no pager, /en/treatments
  still 24 with page 2 opening at position 25.
- **UNDER A RUNNING INGEST THE RENDER CHECKS THEMSELVES TAKE MINUTES**, and a
  ten-minute tool call was moved to the background twice. The pages were right each
  time; the clock was the ingest's. Verify timings only on a quiet database.

- **THE SPINE WAS REWRITTEN ON EVERY LEAF UPDATE, AND THAT IS WHERE THE SEVENTH
  INGEST'S HOURS WENT.** `spine_update_<table>` (0193) set slug, status and
  `updated_at = now()` on the entities row whether or not slug or status had
  changed. Measured mid-run: `entities` 62,210,795 cumulative updates against 31,593
  inserts; the OSM providers upsert — `SET place = EXCLUDED.place`, a column the
  spine does not carry, 1.4M rows — ran for over an hour because each leaf update
  rewrote an entities row and maintained every index on it. The ninety leaf guards
  (b8698ff) could not help: `place` genuinely differs on every run, because the
  ingest writes the COUNTRY as a coarse place first and refines it to the district
  later. 0250 guards the trigger on (slug, status) per table, proven in its own
  transaction on a provider row; **apply only on a quiet database** — replacing a
  trigger function under a running ingest invalidates plpgsql caches mid-statement.
  Consequence to know: `entities.updated_at` now moves only when slug or status
  move, so the sitemap's `lastmod` stops claiming forty thousand changes per run —
  and still does not move on a translation edit. A content-derived stamp from the
  source record's hash is the deeper fix and an open item; so is writing the OSM
  place once (`COALESCE(fine, country)`) instead of twice.
- **`pg_stat_user_tables` CANNOT SHOW PROGRESS INSIDE ONE TRANSACTION.** Two samples
  a minute apart read identical counters and looked like a hang; a backend flushes
  its table stats at commit. CPU at 109% and `wait_event_type` NULL were the honest
  signals. Do not read a flat counter as a stuck ingest.

- **TARGET HAD NO HEADER.** Every production page opens with logo, sections, a
  language switcher and the phone; target had a skip link, breadcrumbs and a footer,
  so a visitor on a deep provider page could reach another section only from the
  footer or the home and could change language nowhere. The audit's `nav_items`
  column had said so (prod 1, target 0) and was read as noise. `SiteHeader` renders
  from the model — sections by `sectionLabel` (the same function that heads each
  index and fills the footer), languages by `languages.name` in their own script,
  the mark from the operator's media (rendered only with its intrinsic size, or the
  layout shifts on every page), the phone from the contact plane; the switcher's
  accessible name is production's `Common.change_language` (0251). **It renders from
  the PAGE, not the layout**: a layout does not receive the child route's params, and a
  language switch that lands on the other language's HOME is a drop against a site
  that switches in place — the header carries the path and the visitor's own query.
  Measured on five shapes: 13 section links, 9 language links to the same path
  (`/ar/search?q=knee` from `/en/search?q=knee`), the current language marked, one
  `tel:`.

- **A PAGE WITH NO PICTURE SHARES THE OPERATOR'S MARK.** The detail metadata built
  its og:image from the entity's own media alone, so /app, /join-as-partner and the
  FAQ — pages production shares with a card — shared bare. The home and every index
  already fell back to the operator's logo; the detail shape now does too.

- **THE SEVENTH INGEST COMMITTED (600 min, 2026-09-14) AND DEMOTED 412,968 PROVIDERS
  ON THE SPINE WITHOUT TOUCHING THE LEAF.** Report shape identical to the fourth
  (4,603,968 entities, 1,251,937 parties, 166,280 offerings, 1,497,209 translations);
  241 of 242 posts carry a category and 241 `post_category` edges exist; the operator's
  contact plane reads app 2, email 1, phone 1, social 6, website 1, whatsapp 1. But
  `entities` said 91 providers published where 413,059 had been that morning, while
  `providers.status` still said `published` on 412,968 rows — leaf and spine
  disagreed on nearly half a million rows and no gate looked at both.
  **`spine_insert_<table>` is a BEFORE INSERT trigger, and PostgreSQL fires BEFORE
  INSERT row triggers for EVERY row an `INSERT … ON CONFLICT` proposes, before the
  conflict is detected.** Its body ended `INSERT INTO entities … ON CONFLICT (id) DO
  UPDATE SET slug, status = EXCLUDED.status, updated_at = now()`, so the OSM upsert —
  1.18M rows proposed as `draft`, conflicting on every one, updating only `place` —
  wrote `draft` onto every existing spine row from a trigger that could not know
  whether the row it was handed would be inserted at all. The 0162 publish rule was a
  one-shot migration, nothing re-derived it, and section 9 then faithfully projected
  91 published providers: 24 of 31 facility types demoted, the providers index reduced
  to the verified ninety. 0252: the spine INSERT does nothing on conflict (an existing
  spine row is the BEFORE UPDATE trigger's business, guarded by 0250); the spine is
  re-synced from the leaf on every leaf table with a status; proven on a published
  provider proposed as draft under `WHERE false`. **Read leaf and spine together
  whenever a count moves**: `SELECT l.status, e.status, count(*) … GROUP BY 1,2` is one
  query and it named the mechanism in a minute.
- **WHY THIS RUN TOOK TEN HOURS IS STILL NOT MEASURED.** Dead tuples were under 11%,
  every big table had statistics, no lock waits, CPU pinned at one core throughout;
  the no-op guards should have made it cheaper. The one instrumentation that would
  have answered — `SET LOCAL log_min_duration_statement = '120s'` in the preamble —
  logged nothing to the container's stderr for the whole run although the role is a
  superuser and the SET is accepted. Until that is understood, statement cost has to be
  read live from `pg_stat_activity.query_start`. Both open.

- **THE POST-INGEST SEQUENCE OF 2026-09-14, MEASURED ON A QUIET DATABASE.** `post-ingest.sh`
  (scratchpad) ran: migrations 0248–0252 (0252 re-synced 414,342 spine rows — providers
  412,968, devices 1,369, topics 5 — and 46 spine-insert functions no longer overwrite an
  existing spine row), adopt, access (providers anonymous 413,059 = published), Directus
  restart, `read-source --only catalog` (274 read, 273 changed: the three prose fields
  arrived on all 274) and `--only categories` (47 changed), the four translation upserts
  lifted verbatim from the ingest, the static-page importer, then the read models in the
  ingest's own order — edges 409s, topic status 6s, url paths 53s, redirects 6s,
  entity_text 278s, summaries 240s, choices 1s. **The importer's first run died on a
  `ReferenceError` of my own making**: moving the store-url block above the page table
  carried `const social = …` with it and left `SOCIAL_JS` declared below — the same TDZ
  shape the block was moved to avoid. Rendered, fresh cache: the treatment page carries
  **16,734 characters against production's 17,013** with "Symptoms & causes" and
  "Diagnosis & treatment" sections in both locales; the blog post lists its category and
  eight category-mates with pictures ("More in Medical Tourism"); /providers opens with
  57357, ABC, Al Mehwar, Al Safwa — 24 cards, 24 pictures, no branches; Cairo's network
  reads Providers and Doctors; the app page carries its store buttons and a
  MobileApplication node; the switcher's Arabic name is on. 154 of 189 published
  treatments have an overview and symptoms text — production has none for the other 35.
  Still short: the category page (8,248 characters against 13,148; production lists each
  procedure's description under the hub).
- **A SIBLING ANCHOR MAY BE A CONCEPT AGAIN.** Restricting anchors to url parents and
  parties silenced "More in {category}" on every blog post — a post's category is a
  concept and a post has no url parent — to spare hospital pages a "More in Hospital"
  heading over other hospitals, which is odd English and a correct list. Order now: url
  parent, party, any non-place concept.

- **THE FULL SUITE ON THE REBUILT CORPUS: 14 of 17 green, and each of the three said
  something true.** `neutrality` asserted every mounted kind appears on its index and
  met `kinds.listed` (fixed: an unlisted kind is asserted present in `mounted`, absent
  from `types`). `published-urls-failure` starts its own server on **3399** and found
  mine there — kill the local server before `npm test`, as the notes already said.
  `production-parity` found one url gone: `/en/treatments/fertility-and-reproductive-
  health/vaginal-and-perineal-repair`, a catalogue item **production created after the
  seventh ingest had started**; the re-read brought its record in (274, "1 new") and
  only an ingest turns a record into an entity. **And `treatments.category` was filled
  ONCE by 0203 and never by the ingest** — the "rebuilt only by a migration" class, a
  fifth instance — so even after an ingest the new item would have had no category, no
  edge, no crumb and no "More in", and a recategorised item would never move. The ingest
  now carries it (three guarded UPDATEs after the catalogue inserts); the new record was
  landed by a one-shot lifted from the ingest's own statements plus the read-model chain.
  **A parity gate that samples deterministically is how a record created upstream an
  hour ago becomes visible**: nothing in the kernel can know production grew.

- **THE FULL FRONTBASE SUITE IS GREEN ON THE REBUILT CORPUS — 17 of 17, 5 minutes**
  (2026-09-14 22:09, port 3399 freed first, fetch cache wiped): neutrality, access,
  curation, render, api, channel, intake, macrocare, quality (one warning), seo-signals,
  earning-urls (187 of 187), production-parity ("every url production publishes resolves
  on target"), published-urls (228 of 228), published-urls-failure. The new catalogue
  record's nested url answers 308 to a live page in both locales with its clinical
  sections and category-mates. The quality gate's one warning is not named in the
  runner's summary; run `quality.test.mjs` alone against a server to read it.

- **THE REPRESENTABLE GATE IS A WRITE, AND ITS OLD REBUILD DAMAGED WHAT IT MEASURED.**
  `entity_text` is written by two section-9 functions — `rebuild_entity_text()` and then
  `rebuild_generated_summaries()`, 606,133 derived rows on 2026-09-14 — and the gate
  snapshotted the table, re-ran only the first, and reported "606,133 no longer
  derivable" on a projection that was exactly current. Worse: the gate LEAVES its
  rebuild in place, so from 23:20 to 04:30 `entity_text` had no generated summaries at
  all. The corrected gate (both functions, `generated` compared) then reported the
  mirror image — "606,133 missing" — because the snapshot it took was the damaged
  state; that run restored the rows, and the next run is the proof. A gate that
  rebuilds must rebuild exactly what the ingest rebuilds, or it is the drift it exists
  to catch. 52 minutes per run on this corpus.
- **THE CORPUS GATE ATTRIBUTES A RECORD'S PROSE TO EVERY KIND THE RECORD IS TRACED TO.**
  After the field-stats rebuild (1,350s) it listed eleven fields "with nowhere to go":
  ten were the catalogue item's own prose and the advisory listing's copy reported under
  `offering`, because the operator's-services block traces one catalogue row to its
  service AND the offerings derived from it, and a partners_catalog row yields an
  offering AND a listing. The prose has a home on the resource and the listing; under
  the agreement it correctly has none. 0253 declares the three carries that were real
  gaps — `communities -> company` (carried and traced since 0233 with no mappings row),
  the five listing fields on `partners_catalog -> listing`, and `social`/`apps` on the
  importer's contact record — and the double-attributed prose is exempted with its
  reason in `NOT_CARRIED`, the map the translations loop reads. **The register map
  (`NOT_CARRIED_EXTERNAL`) is a different object**: a first placement there changed
  nothing and would have been flagged stale, which is how the two were told apart.

- **EVERY GATE IS GREEN ON THE REBUILT CORPUS (2026-09-15 05:05).** Corebase: sql,
  runnable, constraints, duplicates, kernel (19 addressable kinds all published by a
  channel; 23 sources each read or explained), offers (116 assertions), verbatim,
  corpus (56 of 66 source fields have a home, 26,266,246 characters carried; the ten
  without one are the double-attributed prose, exempted with the reason), representable
  (`entity_text` 2,562,404 rows current, edges 2,806,193, choices 75 — 1,563s alone),
  app (2 of 17 dead, both app work). Frontbase: 17 of 17. The quality gate's one warning
  is `/sitemap.xml took 48.1s cold` — the enumeration file's first build, already
  written up under the sitemap index; kernel-side materialisation stays the deeper fix.
  253 migrations.

- **THE KERNEL HELD 1,042 GALLERY PICTURES AND THE PAGE SHOWED THE HERO ALONE.** 90
  published providers, 203 doctors and 51 destinations carry two or more media rows, and
  the site this replaces renders a gallery on its partner and destination pages
  (`Partners/PartnerDetails/Gallery`, `Destinations/GallerySwiper`); target rendered
  `hero` and nothing else. The detail page now renders the entity's OWN remaining
  pictures — roles named positively (gallery, primary, logo), never an inherited one,
  which depicts the parent — as a grid of contained square thumbnails under the hero,
  named by the language's `gallery` label (0254, production's `Common.Gallery` in
  nine), with the JSON-LD `image` carrying the set. Shifa Hospital 17, Al Mehwar 17 in
  Arabic, Cairo 15. **A gallery the kernel already holds is the cheapest no-drop there
  is; the audit's image counts had been read as "target shows more" because the cards
  outnumbered production's — the pictures OF the entity were what was missing.**
- **THE STATIC PAGES' OWN PICTURES ARE MEDIA NOW** (`import-page-media.mjs`): the join
  page's dashboard illustration as its hero, the app page's photograph and its three
  screenshots, read from `macrocare-next/public/images` — the assets production's own
  page components render — as media rows on the page entities, into the same plane and
  the same gallery. Not carried, by decision: decorative icons, the store badges (the
  links already exist), and the quotation page's QR code — **a page with one picture
  promotes it to the hero**, and a QR code as the hero of the enquiry page misrepresents
  the page; it was carried, seen rendered as a 960px hero, and removed. Idempotent
  (media id from slug + file name; re-run reports "6 already carried"), a row written
  only after the upload reads back with bytes and dimensions, and `npm run access` moves
  the files into the public folder ("6 published image(s) were unreachable" → served).

- **A PICTURE MAY BELONG TO ONE LANGUAGE (0255–0257).** Production's blog keeps THREE
  files on a post with an Arabic hero: the post's `image`, the English translation's
  `image` — the same bytes and dimensions uploaded again under a new id — and the Arabic
  artwork with Arabic lettering. The media plane keyed one primary per subject, so the
  Arabic reader saw the English artwork on those posts. `media.locale` (NULL serves every
  language), one locale-less primary per subject and at most one per (subject, locale);
  `mediaFor` takes the page's locale — a picture set to another language is dropped, one
  in this language is put first, so hero, card thumbnail and og:image pick it without
  knowing why. **Two wrong turns, each caught by the row count:** comparing the
  translation image's id against the existing primary's `storage_id` could never match
  (the legacy import gave it a LOCAL file id) and wrote 7 English duplicates; comparing
  against the post's production `image` id still wrote them, because the English image
  is the post's picture under a second id. The rule now: same id OR same (bytes, width,
  height) is the post's picture again. Result: 7 posts carry an Arabic hero, shown on
  /ar and on the Arabic blog index's cards, the English pages unchanged. **Not carried:
  10 translation images on 5 posts whose file rows on production have no width/height**
  — the kernel refuses a raster image without dimensions (layout shift), and production's
  own file rows lack them.
- **THE PHONE HEADER SCROLLS INSTEAD OF WRAPPING.** Thirteen section links and nine
  languages wrapped into five rows at 375px and put the h1 at 331px; each nav row is one
  sideways-scrolling line under 40rem, every link reachable with no script, the
  scrollbar thinned rather than hidden. Measured in the pane: h1 at 246px, header 164px,
  no horizontal overflow, the gallery at two columns — against production's h1 at 574px.
  **`window.innerWidth` under the pane's phone emulation reports the pane's width**;
  read the layout (grid columns, row heights) rather than the reported viewport.

- **THE FULL SUITE IS GREEN AGAIN WITH THE GALLERIES, THE PAGES' PICTURES AND THE
  PER-LANGUAGE HEROES — 17 of 17, 5 minutes, 0 quality warnings** (2026-09-15 05:51; the
  earlier warning was the cold sitemap build, warm this time). The render test now
  asserts the gallery on a provider in both locales with the JSON-LD image set, the join
  and app pages' pictures, and a post's Arabic hero beside its English one.

- **A TYPED ROW WRITTEN OUTSIDE THE INGEST REBUILDS THE READ MODEL IT TOUCHES.** After
  the blog re-reads the corpus gate was stale (1,161s to rebuild the field stats) and
  then green — 56 of 66 fields have a home, 26,266,246 characters carried. The
  representable gate then reported `entity_edges` "12 missing": exactly the six page
  pictures and the seven Arabic heroes minus the removed QR code, every media row this
  session wrote outside the ingest, each an entity with a `media_of` edge that only
  section 9 would have projected. `import-page-media.mjs` now runs
  `rebuild_entity_edges()` after it writes, the way `import-static-pages.mjs` rebuilds
  `entity_text`; the gate's own rebuild had already put the twelve in place, and the
  gate re-run alone proved it: **entity_text 2,562,404 current, entity_edges 2,806,205
  current, choices 75 — 1,340s (2026-09-15 07:10). Every Corebase gate and all 17
  Frontbase test files are green on this corpus.** 257 migrations.

- **THE CATEGORY HUB PRINTS EACH CHILD'S WHOLE SUMMARY.** Production's orthopaedics hub
  carried 13,148 visible characters and target's 8,248, the difference being the cards'
  160-character cut applied to the procedures the hub exists to compare. A card whose
  kind declares the page's kind as its url parent now shows its full brief; everywhere
  else the cut stays. Measured after the rebuild: the hub at 12,903 (Arabic 11,198), the
  procedure and provider pages unchanged, render and quality gates green, 0 warnings.

- **THE EIGHTH INGEST WAS LAUNCHED 2026-09-15 07:20 as the convergence run** — the suite
  17 of 17 again after the hub change, the static gates green, the registry re-adopted
  for `media.locale`, no client transaction open. It is meant to prove three things the
  one-shots landed by hand: the catalogue's category, clinical prose and per-language
  pictures arrive through the ingest's own statements; the spine is no longer rewritten
  on every leaf update (0250) nor demoted by a proposed row (0252); and how long a
  converged run takes with both in force, against the seventh's 600 minutes. Its output
  is `ingest-8.out` in the session scratchpad; the log lines to read first are the 8e
  sweep breakdown and the report's `UNATTRIBUTED` count.

- **THE CROSS-CUT HEADING NAMED THE PLACE FIRST, AND FIXING THE WORDS FOUND THREE
  MORE DEFECTS UNDER THEM** (2026-09-15, Frontbase f783c09 + bf7e996). Hassan read
  `مدينة الشيخ زايد في تبييض الأسنان` ("Sheikh Zayed City in teeth whitening") off
  `/ar/destinations/sheikh-zayed-city/teeth-whitening`. The heading template
  `{subject} in {facet}` was filled in URL ORDER, so every place-first page — 72% of
  production's sitemap — put the place before "in": h1, <title>, summary line, the
  FAQ's questions. The summary line was also a hardcoded English sentence under an
  Arabic heading. `crossCutNames()` now decides by NATURE (the kind whose nature is
  `place` goes after "in"; when neither is a place the url order stands) and the note
  comes from the language's `facet_summary` template. Then, going deeper:
  - **The two urls of one pair were two different pages.** `/treatments/neonatal-care/cairo`
    listed ONE card and `/destinations/cairo/neonatal-care` SEVEN, each self-canonical —
    two indexable copies with different content. The intersection was read from ONE
    side (the subject's neighbours filtered by the facet); from the treatment's side
    its providers relate to Cairo only when they sit on the city itself, and most sit
    in districts, which only the hierarchy expansion from the PLACE's side reaches.
    `resolveCrossCut()` (src/data.js) reads both directions and unites them.
  - **The first entity sharing the slug won.** "cairo" is a governorate AND a district
    inside it; from the treatment's side the district came first, intersected with one
    provider, and the loop stopped there — one card, canonical `/areas/cairo/…`. Every
    candidate is tried now and the fullest wins ("in Cairo" means the Cairo that has the
    thing in it). The subject is never its own facet: `/treatments/x/x` is 404 on both
    surfaces where it used to render "x in x" with all of x's neighbours.
  - **The metadata had its own resolver.** `generateMetadata` resolved the facet with a
    `limit=1` read, so `<link rel=canonical>` named a different Cairo than the page
    beneath it. One resolution per request now, shared through a React `cache` holder
    keyed on PRIMITIVES with the promise parked inside — the page and the metadata each
    hold their own entity object, and `cache` keyed on the object would miss.
  - **One canonical per pair: the place-first url, with the CHOSEN facet's kind prefix**
    (`destinations` for the governorate, `areas` for the district) — canonical link,
    JSON-LD ids, breadcrumb; hreflang follows it. The thing-first url stays reachable
    and points there. The eyebrow names the THING's kind and the share image is the
    thing's picture (then the place's, then the operator's mark) from either url, so
    the pair reads as one page and not as two. Verified on a fresh cache: both urls 7
    cards, "7 of 21 …", canonical `/en/destinations/cairo/neonatal-care`; Arabic
    `رعاية حديثي الولادة في القاهرة` on both, note in Arabic.
  - **The JSON API ignored the third segment** and answered the subject's own detail —
    the "suffix the renderer ignores" defect, still live on the surface a native client
    reads. `/api/v1/<prefix>/<slug>/<facet>` now serves the cross-cut (`thing`, `place`,
    `canonical_path`, `total`, `matched`, `items`) from the same resolver.
    `api.test.mjs` asks it from either end and asserts one set, one canonical, and the
    self-facet 404; `render.test.mjs` asserts both urls list the same cards and canonical.
  - **A CROSS-CUT IS A CONCEPT IN A PLACE, AND NOTHING ELSE IS ONE** (Frontbase 34cbb0d).
    The facet nav offered every dimension the walk reached and every pair rendered:
    "Neonatal Care in Vascular Surgery", "Shifa Hospital in Advanced Diagnostics", "Cairo
    in Maadi", "Neonatal Care in Shifa Hospital" — 40-odd indexable, self-canonical pages
    per treatment, 68 per provider, 232 per city, whose "in" means nothing and which
    production never had. `isCrossCutPair()` decides by NATURE: one side `place`, the
    other `concept`, either order — production's own inventory shape. A pair that is not
    one resolves to nothing, so production's nested `/{prefix}/{category}/{item}` url
    (two concepts) reaches its declared redirect — 308 to the flat url — and anything
    undeclared is a 404. The nav links a pairing dimension's cross-cuts and every other
    dimension's OWN pages, so "Cairo by Area" still reaches Maadi at Maadi's address.
    Measured: the treatment page's cross-cut links 40+ → 26 (places only), the provider's
    68 → 0, Cairo's 232 → 228 (its areas and providers now link their own pages).
  - **READING BOTH DIRECTIONS MADE THE FACET'S SIDE AN UNBOUNDED READ.** `relationsOf`
    fetches every edge with `limit=-1` and hydrates every neighbour before one is tested;
    asked of the FACET, `/destinations/cairo/hospital` — `hospital` has 247,094 inbound
    edges, 83,517 of them from published rows (anonymous Directus already filters to
    published; `pediatric` reads 56 of its 3,547) — answered **500 after a 40s timeout**.
    Each side is now read raw with a cap of 1,000 edges, joins bridged in both
    directions, and only the MATCHED are hydrated; a side wider than the cap is skipped,
    the other direction answers, and the summary line's total for that side is null —
    the page says nothing rather than a wrong number. That page: 6s, 11 cards, no note;
    `/facilities/hospital/cairo` the same 11 under one canonical;
    `/specialties/pediatric/cairo` and `/destinations/cairo/pediatric` 35 cards each.
    **A degree measured on the leaf is not the degree the renderer sees** — psql said
    3,547 for `pediatric`, the API 56 — so bound on what the client actually receives.
  - **THE CARDS ARE RANKED, SO BOTH URLS LIST THEM IN ONE ORDER** (Frontbase 3259f5a).
    The union arrived in traversal order — the subject's side first — so the party that
    sat on the city itself led the hospitals in its districts, and the two urls of a pair
    could show the same seven in different places. `assurance_rank` is a spine column:
    one sliced read ranks the matched set, ties fall to label then id. Verified on two
    pairs: identical order from either url, the rank-2 providers first, the API in step.
  - **A parity sweep under the ingest's IO is not a parity reading.** Run beside ingest 8
    it reported 95.50% with 22 "GONE"; every one was a 500 or "no answer" from a fetch
    timeout (18 TimeoutError, 3 fetch failed in the server log), on blog posts and
    specialties the change never touched. Re-run on the quiet corpus after the commit.

- **THE EIGHTH INGEST COMMITTED IN 4h32m AGAINST THE SEVENTH'S 600 MINUTES, AND
  PROVED ALL THREE THINGS IT WAS LAUNCHED FOR** (07:21:47 → 11:54, 2026-09-15).
  Verified directly on the committed corpus, not from the report:

  | what it had to show | reading |
  |---|---|
  | the spine is not demoted by a proposed row (0252) | published providers **413,059** |
  | leaf and spine agree | drift **0** |
  | the catalogue's category arrives through the ingest | 198 treatments with a category |
  | the clinical prose arrives through the ingest | 165 treatments with symptoms text |
  | the per-language pictures survive an ingest | 7 |
  | a post's category edge | 241 of 242 |

  So 0250 (the spine trigger guarded on slug and status) and 0252 (the spine INSERT
  doing nothing on conflict) are together worth **more than half the run time** —
  the one measurement the seventh ingest could not produce. The one-shots that had
  landed those facts by hand are now redundant: the ingest's own statements
  reproduce them.
  - Its own NOTICEs: facility types 1,184,196 providers classified over 1,204,134
    links; 62,510 practitioner-specialty links over 62,228 practitioners; crawled
    procedures 50,655 understood and 0 new (a converged corpus reports converged);
    enquiries 2,412 of 2,412; patients 646, bookings 218 of 218, records 154 of 154;
    addresses with a country 655,028 of 655,028; contact points 608,806.

- **A URL WAS THE SOURCE'S OWN REFERENCE ON 412,968 OF 413,059 PUBLISHED PROVIDER
  PAGES — APPLIED AND VERIFIED** (2026-09-15, Corebase 0258). Hassan read
  `/ar/providers/osm-way-359184726` off the running site and said what it should be:
  the name, in English, and never the source reference. Measured on the committed
  corpus:

  | shape | rows |
  |---|---|
  | `osm-<type>-<id>` — the OpenStreetMap object's own address | 410,890 |
  | `crawl-us-uk-bookimed-com-clinic-<name>-<digest>` | 2,078 |
  | name-shaped (production's own partners, from the CMS) | 91 |

  The second is worse than the first: it publishes the CRAWLER's path, the SOURCE
  SITE's host and a digest on a page whose `<h1>` has read "Dental Bosphorus" all
  along. **The name was never missing** — 410,877 of the OSM rows carry one. Nothing
  caught it because every gate asked whether a url RESOLVED and none asked what it
  SAID; `gate:kernel` now fails on a published url carrying a source reference,
  scoped to rows that have an address (a published `offering` has a derived slug and
  no page).
  - **The url is assembled from the row's own facts in the order a reader would say
    them.** The name alone is unique for 290,539; with the locality 354,918; with the
    street 373,956; the remaining 11,804 take a number, ordered by `id`, which is
    derived from the source record and never changes, so a row keeps its number as
    long as its namesakes do. That is production's own answer
    (`saudi-german-hospital-alexandria`), not a new convention.
  - **27,207 rows have no url-able name at all** — Cyrillic 8,824, CJK 8,780, Arabic
    5,191, Greek 1,378, Thai 153, Devanagari 25 — and OSM offers no `name:en` for any
    of them (measured: zero contain a single Latin letter in either tag). Romanising
    is authoring a spelling, which this kernel refuses for country names and specialty
    labels and refuses here; for CJK it is not even deterministic. So their url says
    what the thing is and where it is, from two facts the kernel already states in
    English — every one of the 27,207 has a facility type and a country.
    **Open:** OSM's `int_name` tag is exactly "the name in Latin script" and the
    reader does not ask for it; measure it on a quiet corpus and widen the name
    COALESCE if it carries these rows.
  - **`as_slug` DELETED accented Latin letters instead of folding them.** "Complejo
    Hospitalario Sótero del Río" became `complejo-hospitalario-s-tero-del-r-o` and
    "Farmácia Avenida" became `farm-cia-av` — a letter dropped out of the middle of a
    word, leaving a dash. It now folds through `unaccent`, behind an IMMUTABLE
    wrapper because 14 tables carry a CHECK that reads `as_slug` and the CHECK is a
    PATTERN (`^[a-z0-9][a-z0-9_.-]*$`), not `slug = as_slug(slug)`, so changing the
    function is safe. `unaccent` leaves every other script alone.
  - **The ingest derives the slug in section 9 before `url_paths`**, so it converges
    on every run rather than only in the migration, and the crawled inserts stop
    writing their transient slug back over it. A provider a CMS record names keeps
    the slug the editor gave it — the scope is PROVENANCE, not a pattern.
  - **A derived slug may not itself be source-shaped, and that is also what makes the
    write safe.** A unique index is maintained row by row within a statement, so an
    UPDATE that moved a slug from one row to another can fail halfway even though the
    final state is unique; old and new live in disjoint namespaces, so no such swap
    can arise.
  - The 66,337 draft crawled doctors carry the same shape and are converted the day
    they publish — a practitioner's fallback is a specialty rather than a facility
    type, and while they are draft no reader can see the defect.
  - **THE MIGRATION REFUSED ITSELF, AND IT WAS RIGHT TO.** Its first assertion asked
    whether the OUTPUT looked source-shaped, matching `-[0-9a-f]{8}$` for the digest
    `crawl_slug` appends — and **every digit is a hex character**, so it rolled back a
    seven-minute transaction over five providers genuinely named `dar 13092020`,
    `Clinique Sainte Nancy 21263368` and `Assistance medicale cel: 91691135`. Ask
    about the DERIVATION, not about the shape of its result: the assertion is now
    that every derived slug BEGINS with the row's own name, and the gate asks by the
    readers' own prefixes (`osm-`, `crawl-`, `retail-`, `rxterms-`), which a name
    never starts with — `osmanli-…` does not match `^osm-`.
  - **Applied on the quiet corpus, 18 minutes**: 1,184,090 provider urls derived,
    **0 published urls naming a source** (from 412,968), 413,059 published providers
    all addressable, leaf/spine drift 0, `gate:kernel` green on 414,712 published
    urls. A reader now gets `/en/providers/57357-childrens-cancer-hospital`,
    `/providers/permanence-medicale-de-la-riviera` (the accent folded),
    `/providers/rhumatologue-blois` (a repeated name disambiguated by its town) and,
    where no English name exists, `/providers/pharmacy-russia-2`.
  - The write no longer relies on old and new being disjoint namespaces. That holds on
    the first run and not on a later one where a renamed provider takes a name its
    neighbour is giving up; the case is detected and those rows are parked on their
    own id before being placed, because a unique index is maintained row by row within
    a statement.

- **83% OF PRODUCTION'S SITEMAP IS THE CROSS-CUT SHAPE AND TARGET'S SITEMAP NAMED
  NONE OF IT — APPLIED AND VERIFIED** (2026-09-15, Corebase 0259 + Frontbase).
  Measured against production's own sitemap: of its 14,127 urls, **11,743 are
  `/{locale}/{place}/{thing}` or its reverse**, resolving to **2,564 distinct pairs**
  — 1,323 under `areas`, 1,038 under `destinations`, 150 under `treatments`, 17 under
  `diagnostics`, 3 under `services`. Target serves every one (`production-parity` is
  green on that shape) and `enumerateUrls` emitted index and detail urls only, so a
  crawler learned of the page type that earns only by following a link.
  - The renderer's own comment says why: 232 x 62 cells, most empty, so listing them
    means computing every intersection on every request. True of computing it in the
    RENDERER. It is a read model — the same class as `entity_edges`, `url_paths` and
    `topic_status`, each of which was once recomputed per request or written once by
    a migration. `rebuild_cross_cuts()` derives the non-empty (concept, place) pairs
    from `entity_edges` **by `kinds.nature`** — a party reaches a concept directly or
    across an agreement that joins the two, and is located in a place or up to three
    levels above it — naming no column, relation or vertical.
  - **The place-first url only**, because that is the canonical the page declares and
    the one production indexes; listing both orders would put two urls for one page
    in the sitemap. A pair is listed only in the locales BOTH ends are named in.
  - **`cross_cuts` takes a surrogate key.** Writing (thing, place) as the PRIMARY KEY
    is the mistake 0174 forbids — Directus addresses a collection by ONE primary key
    column and answers "you don't have permission to access collection … or it does
    not exist" otherwise — and it is also what lets the sitemap page the table without
    skipping the rest of a thing's places at a page boundary.
  - **`access.mjs` counts what anonymous actually sees**, because the sitemap's read
    is wrapped in a catch (a renderer ahead of its migration must still build a
    sitemap) and a missing grant would drop the whole shape with every gate green.
  - **Measured after applying: 8,762 pairs over 300 places and 298 things** — 3.4x
    production's 2,564, every one non-empty — and **31,097 cross-cut urls in the
    sitemap**, where there were none. A spread of six across six locales all resolve
    200 and read thing-first in their own language: `Plastische Chirurgie in Riad`,
    `الجلدية في الإسكندرية`, `Лечение рака мозга в Гиза`,
    `İzmir içinde Bariatrik Cerrahi`, `Cirugía cardiotorácica en Sivas`.

- **A DERIVED PAGE IS A PAGE ONLY IF SOMETHING PUBLISHED IS ON IT** (0260, and
  `published-urls` is what found it). 0259 required both ENDS of a cross-cut to be
  published and said nothing about the parties BETWEEN them, which are what the page
  renders. One run after the sitemap began naming them, **231 of the sampled urls
  404'd** — the first `/ar/areas/bab-sharq/neurology`, whose single member is
  `andalusia-al-shalalat-hospital`, a DRAFT provider. 66,337 crawled practitioners and
  most crawled providers are held in draft on content; their specialty and place edges
  are real, so a rule that asks only "is some party related to both" finds them and
  offers a reader a page with nothing on it. It is the soft-404 rule this kernel
  already applies to a concept with no published member, one table over.
  - **AND THE KERNEL MUST COUNT WHAT ANONYMOUS CAN SEE, NOT WHAT THE DATABASE HOLDS.**
    The renderer reads `entity_edges` through a grant filtered to a PUBLISHED SOURCE,
    so an edge out of a draft is invisible to it — a draft place does not carry a
    party up to its city, a draft offering does not bridge a provider to a treatment.
    Deriving from every row in the table made the kernel generous about exactly the
    rows the reader cannot follow. The rebuild now materialises the visible edges once
    and works from those, so both sides answer the same question.
  - 8,762 pairs become **7,329**, still 2.9x the 2,564 production publishes, and
    `members` is the number the page shows rather than a promise — which matters,
    because it is what the facet nav prints beside each link.
  - **AND THE SUITE INHERITED THAT FILE, WHICH IS HOW A CORRECT FIX READ AS 245
    BROKEN URLS.** `run-all.mjs` builds and serves but never deleted
    `.next/cache/sitemap-entries.json`, so the run after the migration sampled a
    list written before it: every one of the 245 was a cross-cut 0260 had removed
    minutes earlier, the pages were right and the list was old. Run alone against a
    server on a wiped cache the same test is green — **930 of 449,284 sampled, all
    serve**. The suite now deletes the file before it builds. This is the
    "FRONTBASE MUST BE TESTED ON A WIPED `.next` CACHE" rule meeting a cache file
    that rule predates: **a build under test reads the corpus, never a file about
    it.**
  - **The sitemap's cache stamp was blind to it.** The stamp counted published
    addressable entities and took the newest `updated_at` — right for index and detail
    urls, and 0260 dropped 1,433 pages while moving no entity at all, so the cached
    enumeration would have gone on advertising them for the whole six-hour window
    while the pages refused them. **A read model the enumeration reads belongs in the
    stamp that decides whether the enumeration is stale.**

- **A CROSS-CUT'S CANDIDATES ARE READ AS IDS AND ONLY ITS MATCHES ARE HYDRATED.**
  Reading a side hydrated every neighbour before one was tested against the other
  side. Hydration is the expensive half and is needed only for the handful that
  match; `crossCut` reads `c.id` and nothing else, so an id stands in for an entity
  until then. The remaining cost is that `crossCut` asks the corpus for each
  candidate's own neighbours a slice at a time, so the cap is on CANDIDATES and it is
  **3,000, because that is a country**: Egypt has 2,499 inbound edges and
  `/destinations/egypt/hospital` is a page production publishes — at a cap of 1,000
  both sides of that pair were skipped and it 404'd. The summary line's total is
  paid only when its side is under 400; above that the page says nothing rather than
  a number it cannot stand behind. Cards are capped at 60, the same number the
  "a small section is one page" rule uses, and pictures are read only for those.
- **A FACET HEADING NOW SAYS WHETHER THE DIMENSION OFFERS CROSS-CUTS OR PAGES.** The
  pair rule left half the groups leading to the entity's own page while every group
  was still headed "X by Dimension" — "SHIFA Hospital by Specialty" over links to the
  specialties themselves, which promises a filtered view and delivers a list. A
  pairing group keeps the "by" heading and links the cross-cut; any other is headed
  by the kind's own plural.

- **EVERY GATE GREEN ON THE EIGHTH INGEST'S CORPUS WITH BOTH FIXES IN** (2026-09-15).
  Frontbase **17 of 17**, including `production-parity` ("every url production
  publishes resolves on target"), `earning-urls` 187 of 187, `published-urls`
  **930 sampled across 930 page types, all render** (the sample quadrupled when the
  sitemap gained the cross-cut shapes), and `quality` with 0 warnings when run on a
  warm sitemap. Corebase `gate:kernel` green on **414,712 published urls, none
  naming the source it was read from**.
  - **A gate's concurrency is part of what it measures, and here it was measuring the
    wrong thing.** `published-urls` ran 930 cold renders 8-wide immediately after
    `production-parity` sweeps 14,177, and eleven timed out twice — every one served
    a 200 when asked on its own a minute later. Whether a single-container Directus
    survives a cold concurrent crawl is what `published-urls-failure` exists to say;
    this gate asks whether the sitemap is sound, so it now runs 4-wide.
  - **OSM's `int_name` is carried from the next ingest.** Measured over the 29,495
    published providers whose name holds no Latin letter: 395 have `int_name`, 8
    have `brand:en`, none has `operator:en`. `brand:en` is deliberately NOT taken —
    it names the chain, not the branch, and a branch labelled with its brand is a
    different claim.

## Target Macrocare — the all-angles check of 2026-09-15 ("check everything")

Hassan asked for a check across every dimension, production parity included, with no
ingest. The stack was down when it started (a restart), so it was brought up first;
`npm run migrate` was the only write until the findings below.

- **`gate:offers` HAD BEEN RED SINCE 0255 AND A NOTE SAID EVERY GATE WAS GREEN.** A19
  — "column exists but is registered nowhere" — named `media.locale`: 0255 added the
  column and its two partial indexes and never registered it. The evening's note was
  true of the gates re-run that evening (corpus, representable) and false of this one.
  **A note that a gate was green is not the gate passing**, which this file already
  says about `gate:constraints` and 0228, and it happened again the same way. 0261
  registers it as a FIELD (it cannot be a relation: `languages` is a kernel table, not
  a kind) and re-asserts the whole of A19 inside the migration, so it cannot register
  one column and leave another. Green: 116 assertions.
- **EVERY IMAGE ON EVERY PAGE CARRIED `alt=""` — 56 of them on one provider page.**
  The empty alt was deliberate and its reasoning is right for a CARD, where the name
  sits inside the same link and an alt would make a screen reader say it twice. It is
  wrong for the page's main picture — the one the sitemap names and og:image shares —
  and wrong for a gallery, where there is no text to be redundant with: `alt=""` says
  "decorative", so seventeen photographs were invisible to a screen reader AND to
  every crawler. The site this replaces writes a name on every image it serves
  ("Shifa Specialized Hospital – Al Shorouk logo"), including its card thumbnails.
  Hero and gallery now carry the entity's own title from the model, translated with it
  (`مستشفى شفا التخصصي – الشروق`), a gallery numbered because seventeen identical alts
  tell a screen-reader user only that they are still in the same list. **The quality
  gate only ever asked whether the attribute was PRESENT**, so 56 mute images passed
  it; it now fails on a hero or gallery image with an empty alt.
- **THE CURATED META DESCRIPTIONS WERE IN THE KERNEL AND NEVER REACHED THE PAGE.**
  `route_seo` holds the site's own descriptions keyed by PATH and only the INDEX
  branch looked them up. /about, /faq, /app, /join-as-partner and /request-quotation
  are root-mounted `page` entities served by the DETAIL branch, so each rendered its
  own TITLE as its description — "FAQ", three characters, against production's 142.
  And `/en/providers` had none at all because the URL contract renames `/partners`
  and the copy did not follow (0262 carries the row, per locale, to the paths the
  rename created — the one case where moving a description between paths is migration
  rather than authoring). Measured after: 119 / 144 / 145 / 68 / 143 / 90.
- **A CROSS-CUT HAD NO META DESCRIPTION AT ALL, ON 27,594 URLS** — the shape that is
  83% of the sitemap the site this replaces earns from, and the one that most needs
  one, because "X in Y" tells a search result nothing about what is on the page.
  Production writes the page's own numbers into a sentence; 0263 carries those words
  as a channel label with a NEUTRAL key (`meta.cross_cut`), en and ar, the pattern
  0245 set for the FAQ templates. **Its first assertion was wrong and useful**: it
  demanded the template reach EVERY channel, which is how it was caught that a
  sentence ending "with Macrocare" was about to be written onto the freight load
  board. It now reaches only a channel that already speaks in that operator's voice.
  Every other locale keeps the language's own translated summary line.
- **ONE SLOW READ 500'd THE WHOLE SITEMAP, AND THAT IS WHAT A CRAWLER WOULD HAVE
  SEEN.** The quality and seo-signals gates both failed on `/sitemap.xml -> 500` while
  the same url served 200 in 142s on a quiet host. The client retries a server error
  once — "a page is several reads, and under a burst the backend answers one of them
  503" — and a read that exceeds the timeout threw straight out of that loop instead.
  It matters most where the reads are many: the sitemap makes hundreds of paged
  requests. Retried once now, for a timeout as for a 503, and the suite wipes the
  fetch cache before it builds.
- **The sitemap index is 142s cold** (was 43–72s when it was written up) and 0.04s
  warm, on a 134MB enumeration file. The durable fix is the one already recorded —
  materialise it in the kernel — and the number is now larger, not smaller.
- **WHERE IT LANDED, MEASURED AFTER EVERY FIX ABOVE** (2026-09-15, 263 migrations):

  | gate | reading |
  |---|---|
  | Frontbase suite | **17 of 17**, quality 0 warnings, sitemap built in 77s cold |
  | production-parity, 200 per shape, concurrency 2 | **2,326 of 2,327 — 99.96%** |
  | the one failure | `/ar/blog/Protect%20Your%20Spine:…`, production's own slug-is-a-title row |
  | earning-urls | 187 of 187 |
  | published-urls | 930 sampled across 930 page types, all render |
  | Corebase sql / constraints / duplicates / runnable / kernel / verbatim | green |
  | gate:offers | 116 assertions, after 0261 |
  | gate:corpus | 56 of 66 source fields have a home, 26,266,246 characters (7m52s) |
  | gate:representable | current — "the client can serve everything the kernel expects it to" (50m25s) |
  | gate:app | 2 of 17 dead, the documented app-work state, not new |

- **PRODUCTION PARITY, SAMPLED 200 PER SHAPE AT CONCURRENCY 2: 2,320 of 2,327 (99.70%)**,
  and re-probing the seven one at a time — which the gate's own output tells you to do —
  left five. Two were 500s under the sweep's own load and serve 200 asked singly.
  - **THE FULL 14,202-URL SWEEP CANNOT BE TAKEN ON THIS HOST AND THAT IS THE
    MEASUREMENT.** At `PARITY_CONCURRENCY=3` on a cold cache, Directus pinned a core
    at 133% and answered `/server/ping` in **29 seconds**; the renderer's reads timed
    out, the target stopped answering, and the number the sweep would have produced
    would have been about Directus's throughput and not about whether urls exist. At
    concurrency 2 it still sat at 113%. The invariant already written here — "a
    single-container Directus cannot serve a cold full-corpus crawl" — now has a
    second measurement and a sharper edge: **the bottleneck is Directus's own process,
    not Postgres**, which sat at 8.5% throughout. Before a cutover this is a CDN and
    ISR question, and 200-per-shape is the deepest honest reading without one.
- **`/en/destinations/germany` ANSWERED 500 AFTER 30 SECONDS, REPRODUCIBLY, AND
  PRODUCTION PUBLISHES THAT URL.** `relationsOf` read both directions with `limit=-1`:
  right for an entity whose neighbours are a handful, wrong for one that a hundred
  thousand rows point AT. Measured: **38 published pages exceed 2,000 published
  inbound edges** — `india` 112,075, `pharmacy` 105,259, `hospital` 83,517, `germany`
  56,462, `clinic` 64,201 — and each read the lot, hydrated the lot and handed the lot
  to the facet walk. Capped at 2,000 per direction ordered by `sort,id`, so the cut is
  stable and only those 38 lose a tail no page renders; a place reaches its real
  network from the other side anyway. After: germany 200 in 10.5s, india 20.7s,
  pharmacy 33.5s, hospital 17.6s, egypt 8.0s, cairo 4.1s, all with cards.
- **A SLUG THE KERNEL REPAIRED 404'd AS A CROSS-CUT.** `as_slug` trims the dashes a
  slug begins or ends with, so "Bone Density Scan (DEXA)" is held as
  `bone-density-scan-dexa` while the site this replaces publishes
  `bone-density-scan-dexa-`. A DETAIL url of such a row is carried by a declared
  redirect; a cross-cut url built from it is not, **because a redirect follows an
  entity and a cross-cut is a pair**. Three of the parity failures were exactly that.
  Normalised in the resolver beside the lowercasing, for the same reason and never
  with a redirect.
- **THE ONE REMAINING FAILURE IS PRODUCTION'S OWN**: `/ar/blog/Protect%20Your%20Spine:
  %20Essential%20Habits…`, a post whose slug in production's CMS is its own title,
  spaces and colon included — already recorded, repaired here by `as_slug`, and a url
  that was never a url.
- **THE SITEMAP BUILD MAKES THE PROCESS UNRESPONSIVE WHILE IT RUNS** — 142s and
  **1.2GB resident** — so the quality gate timed out on it and the gate after that
  concluded there was no server at all. Neither was true and both readings were
  wasted. The suite now fetches `/sitemap.xml` once, patiently, immediately after the
  server starts, because three gates read it and the cost is paid once whoever pays
  it. **The durable fix is still the recorded one**: materialise the sitemap in the
  kernel as a derived projection, the shape `entity_text` and `entity_edges` already
  have.

**Found and NOT changed, because each is a decision rather than a defect:**

- **395,716 published pages have no meta description**, which is nearly every OSM map
  record: they carry a name, an address and sometimes a phone, and no prose at all.
  Production publishes no such page, so this is not a drop against it — but a result
  with no description gets whatever snippet the engine invents. Composing one from the
  facts the row holds (kind, place, address) is the same move the slug fallback makes
  and needs a template per language; the words would be new, which is why it is
  written down rather than done.
- **A provider is typed `MedicalOrganization` where production types a hospital
  `Hospital`.** The kernel knows which of 31 facility types each provider is —
  pharmacy 367,715, hospital 247,094, clinic 186,421, doctor's surgery 179,253,
  dental practice 120,504 — and `topics` has no `schema_type` column, so the page
  falls back to the kind's generic type. Production keeps exactly this map in CODE
  with a CI gate, for the reason its own comment gives: a typo publishes invalid
  markup with no UI feedback. Mapping 31 terms onto schema.org (Pharmacy, Hospital,
  MedicalClinic, Physician, Dentist, DiagnosticLab, Midwifery, Optometric,
  Physiotherapy, Podiatric, Psychiatric, Emergency, PublicHealth, VeterinaryCare,
  MedicalBusiness for the rest) is a decision about what the site claims, on 413,059
  pages. It is the largest remaining AEO gain and it needs a yes.
- **Production shows prices in EGP behind a region picker; target shows USD.**
  Production's country-awareness is client-side only and invisible to Google (already
  measured), so this is a UX difference rather than an SEO one.
- **The home page renders 5,749 visible characters against production's 11,611.**
  Production's home carries thirteen h2 sections including "Hear From Vetted
  Patients" (testimonials, deliberately not carried by the no-fabrication rule) and
  two country-aware headings. What of the remainder is worth carrying is not yet
  measured section by section.

Still open, by decision or upstream: production's testimonials and patient counters (not
carried, by the no-fabrication rule); the static pages' decorative icons and store badges
(layout, not content); five posts whose Arabic hero file has no dimensions on production.

## Target Macrocare — why no Devices or Medications are visible (2026-09-16)

Hassan asked whether their absence is by design. Measured, it is **half by design and
half a route that was never built**, and the second half is the interesting one.

- **THE "NO WEB PUBLICATION" DECISION WAS REVERSED A WEEK AGO AND THE ROUTE NEVER
  FOLLOWED.** 0185 carries Hassan's 2026-09-09 instruction — "everything we have
  collected so far shall be public but at the level of quality of seo, aeo, ux, ui of
  macrocare production" — and implements it: `is_public = true` for both kinds and a
  `rebuild_publishable_status()` that publishes a row only where it has prose over 200
  characters or a brief over 40. **1,375 devices and 10 medications qualify and are
  `published` today.** But `has_page` is false, `url_prefix` is NULL and no
  `channel_kinds` row exists for either, so none of them has an address, an index, a
  sitemap entry or a search result. The file's own invariant says **ROUTING A KIND IS
  TWO FACTS** (the kernel says it CAN have a page, `channel_kinds` says a channel DOES);
  here `is_public` is a THIRD, and 0185 set only that one. So the corpus is published
  and unreachable — which is exactly what a reader sees.
- **`rebuild_publishable_status()` IS CALLED BY ITS OWN MIGRATION AND BY NOTHING
  ELSE** — grep over `core/` returns 0185 alone, while section 9 calls eleven other
  rebuilds. A **sixth instance** of the "rebuilt only by a migration" class after
  url_path, route_redirects, delivery_mode_redirects, topic status and
  `treatments.category`. 0185's own comment claims it is "derived every ingest … and
  corrects in BOTH directions as content arrives", and it is not. Measured
  consequence: **the 10 published medications carry ZERO prose in either locale**
  (brief 0, overview 0 on all 20 translation rows), so under 0185's own bar they
  should be draft; they are published because the catalogue insert copies
  production's CMS status verbatim and nothing re-derives it. The converse is worse —
  a medication that GAINS prose never publishes.
- **AND WIRING IT INTO SECTION 9 WOULD BE A DROP, WHICH IS WHY IT IS NOT DONE HERE.**
  Status does not only decide whether a kind gets a PAGE; it decides whether the row
  is visible at all, including as a line on somebody else's page. Production's
  `/en/partners/el-ezaby-pharmacies` lists all sixteen of these by name under "Stocked
  here" and "Also offered" with no prose whatsoever. Demoting them on the evidence bar
  would empty that section on both sites' equivalent page. **Publishable-as-a-page and
  visible-as-a-reference are two different facts**, exactly as `kinds.listed` (0249) is
  a third fact beside `has_page` and `url_prefix`. The bar 0185 wrote is the right bar
  for a page and the wrong bar for a mention.
- **ROUTING THEM TODAY WOULD PUBLISH 1,369 SOURCE-SHAPED URLS.** The published devices
  are slugged `fda-qat`, `fda-ogq`, `fda-oho` — the FDA product code — which is the
  defect 0258 fixed for 412,968 providers and which `gate:kernel` now refuses. So
  giving these kinds a section needs a slug derivation first, the same work 0258 did.
- **AND THE 1,369 ARE A REGULATORY TAXONOMY, NOT PRODUCTS.** Their names are FDA
  device *classifications* — "Accessory, System, External Fixator, Containing
  Antimicrobial Agent", "Adjunctive Predictive Cardiovascular Indicator" — carrying
  201–1,827 characters of FDA definition (avg 396). Real content, and not the drug and
  device pages 0185 was arguing for. The six that read like products (Standard
  Wheelchair, Blood Glucose Meter, Digital Thermometer …) are production's own
  catalogue rows.
- **NO DROP AGAINST PRODUCTION, MEASURED.** `/en/devices`, `/en/medications`,
  `/en/medication` and `/en/equipment` all **404 on production and on target alike**,
  and `production-parity` is green, so production publishes no url of this shape for
  target to miss. The one url that actually earns — `/ar/blog/keytruda`, #1 organic
  for كيترودا and the whole of 0185's argument — **serves 200 on both sides**; it is a
  blog post on each. Target's pharmacy page carries 10,014 visible characters against
  production's 5,241, with every one of the sixteen named. **The gap is against
  Hassan's own instruction, not against production.**
- **ONE DEFECT FOUND ON THE WAY AND FIXED (0264).** The pharmacy page headed those two
  groups **"Device"** and **"Medication"**, singular, and its FAQPage node published
  *"Which Device are linked to El Ezaby Pharmacies?"* — ungrammatical text an answer
  engine quotes. 0236 gave every kind a plural and **scoped its assertion to
  `has_page`**, so a kind a page can REACH but does not HAVE was never guarded;
  `bridgedRelations` groups a party's offers by the far kind and falls back to the
  singular. Measured over the corpus: of the 44 kinds with no plural **exactly two are
  reachable from a published addressable page** — medication (20 offering edges) and
  device (10) — every other is a plane a reader never meets. Words are production's own
  (`Partner.stocked_here_note`: "These medications and products", "هذه الأدوية
  والمنتجات"), en-US + ar-SA as 0236's rule prescribes, and `الأجهزة` drops the `طبية`
  of `Advisory.assetKind_medical_devices` because **a plural may not narrow what the
  kind claims** — the kind is `device`, and a freight board's devices are not medical.
  The new assertion is derived from `entity_edges` rather than from a list of routed
  kinds, direct and across an agreement, so the next such kind fails on a migration
  instead of being read off a live page. Verified after applying: "Devices |
  Medications" and `الأجهزة | الأدوية`, "Which Devices are linked …".

**THE DECISION WAS TAKEN — "route them properly", 2026-09-16** — and it took four
migrations, because "not routed" was three separate missing facts and the fourth
was a defect the first three exposed.

- **0265 — the publish rule gains its second half, and calling 0185's rule as
  written would have been a DROP.** Prose over 200 characters was the right bar
  for a PAGE and the wrong bar for EXISTENCE: production lists all sixteen
  catalogue rows by name on its own pharmacy page under "Stocked here" with no
  prose whatsoever, so demoting them on the prose bar would have emptied that
  section on the page that replaces it. A resource is now worth a page when it
  has prose of its own **OR a published party offers it** — the rule
  `rebuild_topic_status()` already applies to a concept ("published when
  something published IS it"), one table over, and found by NATURE (an
  `agreement` joining a published party to the thing) so it reads an offering
  here and a charter party on a freight board. Measured first over the whole
  corpus: prose 0 medications / 1,369 devices, offered 10 / 6, **either 10 /
  1,375 — exactly what was published already**, so the migration asserts it moves
  ZERO rows. It also refuses to publish what it cannot name (703 medications
  corpus-wide, all drafts, whose only name is in another script): romanising is
  what this kernel refuses for country names and specialty labels, and the
  alternative — aborting a four-hour ingest on one row — is worse than holding
  it as a draft.
- **0266 — 1,369 of the 1,375 published devices were slugged `fda-qat`.** 0258's
  shape one kind over, scoped by PROVENANCE so a CMS-named row keeps its
  editor's slug (`panadol-extra`, `standard-wheelchair` — and those are also what
  the derivation must not take), with a ladder of the row's own columns: a
  medication is told from its namesakes by strength, then form, then maker; a
  device by maker and model. **It derives only what publishes, which is where it
  parts company with 0258**: every provider is a potential page, but 169,050 of
  the 169,060 medications are NDC package records — the same drug in a different
  pack size by a different labeller — which at the FULL ladder still collapse to
  112,010 distinct forms, so deriving them would manufacture **56,347 numbered
  urls for rows that are not pages**. Section 9 runs the publish rule
  immediately before this, so a row that becomes a page is named in the same run,
  before `rebuild_url_paths()` reads it.
- **0267 — `has_page`, `url_prefix`, `channel_kinds`; the web channel only.** The
  app pins eighteen Directus ids and what a native client lists is its own
  release. **No channel section label**: 0236 gave a channel its own voice where
  production had one ("Medical Network" over /providers, which is no kind's
  plural); this channel has never had a word for these two sections, so the
  honest heading is the kind's own plural and inventing one would be authoring.
- **0268 — 137 of the new urls ended MID-WORD.** `…augmented-reality-video-see`,
  `…adeno-associated-virus-aav-viral-vec`, `…prothrombin-co`. 0258's rule trims a
  cut that lands ON the dash between two words and says nothing about one that
  lands INSIDE a word — which does not matter for a provider's name and matters a
  great deal for the FDA's device vocabulary, whose names are whole sentences.
  `clip_slug` cuts between words; a single word longer than the cap keeps the
  hard cut, because an empty slug is not an address. **Its first assertion
  refused the migration** over one row, and was wrong to: two FDA names differing
  only past the cap both cut back to `…collagen-scaffold`, collide, and one takes
  a number — a numbered slug is deliberately NOT a prefix of its own name, which
  is what the loop is for. The assertion now asks the question only where the
  slug IS a prefix.

**AND THE RENDERER NEEDED NO CODE AT ALL.** Everything flows from
`prefixesFor(model, channel)` — resolver, index, sitemap enumeration, header,
footer and `searchAcross` — so four migrations lit up two whole sections. That is
the neutrality design doing the thing it was built for, and it is the strongest
evidence yet that the registry is the product.

**WHAT A READER GETS, verified in both locales on a fresh cache:**

| | reading |
|---|---|
| `/en/devices`, `/en/medications` | 200, h1 "Devices" / "Medications", 24 and 10 cards |
| `/ar/…` | `الأجهزة` / `الأدوية`, Arabic names where the row has one |
| a device page | `MedicalDevice` JSON-LD, breadcrumb, canonical, **and a meta description derived from the FDA definition** |
| a medication page | `Drug` + `FAQPage`, both stocking pharmacies linked, "Concor by Destination / by Area" cross-cuts |
| search | `wheelchair` → 5 devices, `concor` → 1 medication + 29 providers, where all three returned 0 before |
| urls | `/devices/ultrasonic-body-composition-analyzer`, `/devices/magnetoencephalograph`, `/medications/panadol-extra` |
| `gate:kernel` | **21 addressable kinds** (was 19), **416,097 published urls, none naming its source** |
| cross-cuts | 7,329 → **7,405** — a medication in a city is a real page, and only the 16 stocked rows generate one |

**AND THE FDA'S DEFINITIONS MAY BE PUBLISHED VERBATIM**, which is not an
assumption: `sources.permission` for `fda.openfda` is `open-licence`, and
`gate:verbatim` compared 643,611 translated rows across 17 tables and found
nothing published repeating a RESTRICTED source word for word. Publishing 1,369
pages whose body is somebody else's text is exactly the question that table
exists to answer, and it was asked before the pages went up.

**WHERE THE SUITE LANDED, AND THE ONE GATE THAT IS RED.** 15 of 17 on a warm,
quiet host — render, api, channel, intake, macrocare, **quality with 0
warnings**, seo-signals, neutrality, access, curation, the two static files,
**published-urls 952 of 952** (up from 930 — the sitemap gained the two new
shapes) and published-urls-failure. `gate:kernel` is green on **416,097
published urls, none naming its source**, and the sitemap built in 69s.

**`earning-urls` is RED, and it is a timeout rather than a 404.** Eight of its
187 urls — `/ar/specialties/oncology`, `/en/treatments/advanced-diagnostics` and
their kin — exceed the gate's fetch timeout on a COLD render. Each serves 200
when asked on its own. `production-parity` is red for the same reason at its
default `PARITY_CONCURRENCY=8`, reporting whole shapes "GONE" including
`/{locale}/app` and `/{locale}/treatments`, which are index pages that plainly
exist; the recorded practice is concurrency 2, and `published-urls` passed 952
urls immediately afterwards.

**AND THE COST OF ROUTING WAS MEASURED, NOT ASSUMED.** A/B on the built server,
fetch cache deleted and the server restarted before each reading, so both are
genuinely cold:

| page | routed | unrouted | cost |
|---|---|---|---|
| `/en/destinations/cairo` | 22.0s | 18.2s | **+21%** |
| `/en/specialties/oncology` | 18.6s | 10.5s | **+77%** |

So routing is real and is not the whole story: Cairo is 18.2s cold with the two
kinds unrouted, against the 4.1s recorded in this file — and that earlier figure
was not taken on a wiped fetch cache, which is the same "a warm cache is not a
measurement" rule one level up. What routing adds is two more facet dimensions
("Cairo by Medication", "Cairo by Device" — legitimate cross-cuts, *where to buy
a drug in this city*) and 1,385 newly addressable entities for the walk to reach.

**THE REMEDY IS ALREADY IN THE KERNEL AND THE RENDERER DOES NOT READ IT.**
`cross_cuts` (0259) materialises exactly (thing, place, members) — and `grep`
finds it used in `enumerateUrls` and NOWHERE ELSE. `facetsFor` still recomputes
every intersection per request, hop 1 fetching `entity_edges` with `limit=-1`
for every candidate. Reading the read model on the PAGE, as the sitemap already
does, would make these groups nearly free and would speed every place and
concept page, not only the two new dimensions. **Not done here**: it touches the
highest-earning shapes and needs its own verification pass, so it is written
down rather than attempted at the end of a long one.

**AND A RENDER TIME MEASURED ON `next dev` IS NOT A NUMBER.** Chasing the above
I timed pages on the dev server and read 49s for the home page — then found the
same render issuing **zero** Directus requests, so the seconds were dev-mode
compilation and nothing else. The built server serves the same page in 0.85s.
Time the built server or do not quote the figure.

**A MIGRATION THAT CALLS A SECTION-9 REBUILD MUST ANALYSE, AND TWO OF MINE DID
NOT.** 0267 and 0268 call `rebuild_url_paths()`, which rewrote enough of
`entities` to leave **177,775 rows modified since the last ANALYZE** (taken the
previous morning). The ingest has a whole section 10 for this — "AN INGEST THAT
DOES NOT ANALYSE STALLS THE NEXT READ" — and a migration that runs the same
functions is the same event wearing different clothes. What it cost: an ordinary
Directus read, `postal_addresses` joined through `entities` to `kinds` with the
public-kind filter and `ORDER BY id LIMIT n`, **ran for 37 minutes** and held the
host at 338% while a `next build` beside it timed out collecting page data. After
`ANALYZE entities, kinds, devices, medications, postal_addresses` (7m31s) the
same shape plans as a nested loop over the pkey and runs in **238ms**. I did not
capture the bad plan before terminating it, so that is strong evidence rather
than proof — but the stats were stale, the ingest analyses for exactly this
reason, and the fix held.

**AND `pg_terminate_backend` ON A SLOW QUERY KILLS A POOLED DIRECTUS CONNECTION,
WHICH DIRECTUS DOES NOT SURVIVE CLEANLY.** This file already says to stop an
ingest by terminating the backend rather than the process, and that is still
right — but the cost was not written down. The moment the 37-minute query was
terminated, Directus logged `WARN: Connection Error: Connection ended
unexpectedly` and then began ABORTING requests: `/items/kinds` null after 16.7s,
`/items/channels` null after 5.1s, `POST /auth/login` null after 9.3s, while
`/server/ping` still answered 200 in 84ms. **A half-dead Directus reports itself
as a healthy one on the endpoint everything probes.** Downstream it surfaced as
`earning-urls` reading "corebase returned 401" and `seo-signals` reading "no
Frontbase instance" — two gates blaming their own subject for a backend that had
lost its pool. The fix is a restart; `docker compose restart` SIGKILLed it
(exit 137) and the cold boot then took **~14 minutes** to rebuild the schema
cache, against the 27–61s this file records — the registry has grown. Budget for
that, and after terminating any backend, restart Directus before believing a
gate.

**STILL MISSING, and it is the pre-existing open item rather than a new gap:**
neither index carries a meta description, because `route_seo` holds rows for the
17 paths production itself publishes and **/diagnostics, /services and /areas
have had none all along** — measured side by side. The 10 medication pages have
none either, for the reason already recorded: they carry a name and no prose, and
composing one needs words that are not in the corpus.


## Target Macrocare — the drugs the site writes about, and where they lived (2026-09-16)

Hassan: "why i cant see keytruda in the medications". The rule was working; the
content was on another entity.

- **KEYTRUDA IS FIVE ROWS WITH ZERO PROSE, AND THE MONOGRAPH IS A BLOG POST.**
  Measured: `KEYTRUDA`, `KEYTRUDA QLEX` and their RxTerms twins carry a name, an
  NDC/RxNorm code and **0 characters** of brief and overview, and no pharmacy
  stocks it — so 0265 holds them as drafts, correctly. `/blog/keytruda` carries
  **7,850 English and 8,046 Arabic characters** and is the page that ranks #1
  organic for كيترودا. **And it is 33 brands, not one**: 35 published posts are
  drug monographs averaging **6,870 characters in two locales** — Opdivo,
  Tecentriq, Imfinzi, Ozempic, Harvoni, Sovaldi, Zytiga, Xtandi, Lynparza,
  Tagrisso, Venclexta, Imbruvica, Darzalex, Humira, Ibrance, Prolia… So the
  Medications section held the ten things a pharmacy stocks and none of the drugs
  the site has written about. 0185 named this exactly — "a drug filed as a blog
  post because production had nowhere else to put it" — and the route it argued
  for existed while the content still had not met it.
- **MOVING THE PROSE IS REFUSED.** `/blog/keytruda` ranks; putting it under
  `/medications/` means two indexable pages about one drug or a ranking spent to
  tidy a url. The article stays where it earns and the drug points at it.
- **NO SOURCE MODELS A DRUG, AND MEASURING THAT IS WHAT STOPPED THIS BEING A
  GUESS** (0269). `ndc` 135,164 rows are LABELLER REGISTRATIONS — "Humira" is 15
  rows from AbbVie, Cordavis and a repackager, all form KIT; `retail` 24,570 are
  an Egyptian pharmacy's shelf ("OZEMPIC 0.25 MG 1 PEN"); `rxterms` 9,326 are
  DISPENSABLE PRODUCTS, one row per name, shaped `BRAND (Form)`. Linking a
  monograph to one NDC row would publish a repackager's paperwork as the Humira
  page. The target is the RxTerms row and **the rule is its name shape** — the
  brand, a parenthesised form, nothing between. Measured over all 33: **26
  resolve to exactly one row**, 6 to two (the same drug in two FORMS — Ozempic
  injectable and oral pill, Harvoni pill and pellet), which is why `post_subjects`
  is a junction and not a column.
- **AND THE FALSE POSITIVES FALL OUT BY THEMSELVES, WHICH IS HOW THE RULE IS
  KNOWN TO BE RIGHT.** A first attempt matched the post's first slug token
  against any medication name: `/blog/hand-surgery-in-egypt…` drew **343
  candidates** because NDC registers hand sanitiser, and `advanced-cardiac-care…`
  matched three products literally named "Advanced". Under the name-shape rule
  `advanced` has no `ADVANCED (Form)` row and simply does not match — **no
  blocklist, no stop-word list, nothing hand-maintained**. `lutetium` resolves to
  none too, honestly: RxTerms has no such product. Both are PRINTED by the
  migration rather than dropped.
- **THE PUBLISH RULE'S THIRD HALF, SAID NEUTRALLY: A PUBLISHED DOCUMENT IS ABOUT
  IT** (0270). `document` is a nature the kernel already declares (post, page),
  so this reads an article about a drug here and a spec sheet about a part on a
  freight board — the sentence `rebuild_topic_status()` has always used, with
  "is" replaced by "is about". Read from `entity_edges`, so it follows the
  DECLARED relation rather than the junction. Medications published **10 → 48**.
- **DERIVING A STATUS MEANS REBUILDING THE PROJECTION THAT COPIED THE OLD ONE**
  (0271, and this file has said the first half since section 9 was ordered).
  0270 stopped one rebuild short: `entity_text` went on saying `draft` for the 38
  rows the spine now called `published`, the renderer reads it through a grant
  filtered to published, and so **`/en/medications/keytruda-injectable` served 200
  with the right `Drug` node, the right breadcrumb, the article linked both ways —
  and an `<h1>` reading its own slug.** A 200 with content is what no gate
  catches. Measured before the fix: 38 of 48. The assertion now asks whether the
  projection AGREES WITH THE SPINE, not whether the rebuild ran.
- **AND WIPING `.next/cache/fetch-cache` UNDER A RUNNING SERVER DOES NOT CLEAR
  IT.** After 0271 the page still rendered the slug, through two wipes. Next keeps
  an in-memory layer over the data cache; deleting the directory beneath it
  changes nothing until the process restarts. This is the inverse of the rule
  already here — "a restart is not a cache flush" — and it cost two readings that
  said the kernel was still wrong when the kernel was right. **Also: `pkill -f
  "next start -p 3300"` kills the npx WRAPPER and leaves `next-server` serving.**
  Kill by port: `lsof -nP -iTCP:3300 -sTCP:LISTEN -t`.
- **WHAT A READER GETS**, verified after a real restart, both locales:
  `/en/medications` **48 cards**; `/en/medications/keytruda-injectable` h1
  **KEYTRUDA (Injectable)**, `Drug` JSON-LD, an "Articles" section linking
  `/en/blog/keytruda`; `/ar/…` the same with `المقالات` and the Arabic article;
  and `/blog/keytruda` links back to the drug. Gates: `gate:kernel` **416,135
  published urls (+38), none naming its source**, `gate:offers` 116 assertions,
  `gate:constraints` green, `adopt` 86 relations with nothing unorganised.
  The Arabic heading is the English product name because RxTerms publishes no
  Arabic one — the same honest fallback the crawled corpus already uses.

- **A BOOLEAN IS A WORD, NOT A JSON LITERAL** (0272 + Frontbase 8eef6bf). The
  medication pages said **"Prescription only: true"** the minute they went live —
  `String(true)` — on all 48, about a prescription-only drug. Measured over every
  kind that HAS a page, exactly two boolean fields can reach that definition
  list: `medication.prescription_only`, live on 48, and `trade_item.hazmat`
  ("Dangerous goods"), which has no published member yet and would have said
  `true` on the freight board the day it got one. So this was unreachable until
  the medicines were routed. The words are production's own `Common.Yes` /
  `Common.No` **in all nine locales** — migration, not authoring — and they live
  on `languages.ui_labels`, because yes means the same on a clinic site and a
  load board. The renderer asks the DECLARED `dataType` first and the JavaScript
  type second, so a boolean column arriving as a string still reads. Verified
  rendered: "Prescription only Yes" and `بوصفة طبية نعم`.

- **AND ONE PAGE NOW 500s, REPRODUCIBLY, AND IT IS A PARITY FAILURE.**
  `/en/providers/el-ezaby-pharmacies` answers **500 after 60–143s** on three
  consecutive attempts, and **production serves its equivalent at 200** — so this
  is a drop, not a curiosity. Every other shape checked beside it is fine and
  fast: `fouda-pharmacies` **1.5s**, Shifa 1.6s, the highest-earning doctor page
  0.8s, a treatment 1.3s, Cairo 2.1s.
  - **The difference is degree, not the medicines.** Fouda stocks the same ten
    drugs and six devices and renders in a second and a half. El Ezaby carries
    **481 published inbound edges** (474 branches) against Fouda's 27.
  - **Postgres is IDLE for the whole 143 seconds** — sampled eight times during a
    failing render, every sample `(idle)` — so this is renderer CPU, not the
    backend, and the `/items/entities -> timeout` in the log is the 15-second
    `AbortSignal` firing as soon as a blocked event loop yields. **A timeout in
    the log is not proof the backend was asked.**
  - It is the facet walk's second hop over 481 candidates, made heavier by the
    1,385 resources that became addressable. **The remedy is the one already
    written up above**: `cross_cuts` materialises (thing, place, members) and
    `facetsFor` still recomputes every intersection per request. Not attempted
    here — it touches the highest-earning shapes and wants its own pass — but it
    is now the second finding pointing at the same fix, and this one is a parity
    failure rather than a slow page.
  - **AND BOTH INSTRUMENTS FOR DIAGNOSING IT WERE BROKEN.** Directus's request
    log produced **zero lines for a known-good render** as well as for the
    failing one, so "0 requests" said nothing about either; the earlier reading
    that a dev-server render issued no requests rests on the same broken
    instrument and should be re-taken before it is believed. Check an instrument
    against a case whose answer you already know, in the same session, before
    reading anything into its silence.

## Production frontend — measured 2026-09-10, see `Macrocare-Production-Frontend-Assessment.md`

- **`images.localPatterns` GOVERNS OUR OWN ORIGIN, NOT THE OPTIMISATION PROXY.**
  Narrowing it to `/media/**` — reasoning that belongs to `remotePatterns` —
  made `/_next/image` return **400 for all 28 `/images/*` assets**: the logo in
  every header and footer, the service cards, the badges, the map. Live ~15
  hours. Every gate stayed green for a good reason each: the source files still
  serve 200; the optimizer fails only at request time, so the build compiles;
  and smoke asserts no route returns 5xx, while a broken `<img>` sits inside a
  perfectly valid 200. Found by counting `naturalWidth` in a browser.
  **`scripts/smoke.mjs` now fetches every same-origin `<img src>` from five
  pages** — retrying a 5xx once (the optimizer reads from Directus), never a 400
  (a pattern rule refusing a source that exists is a decision, and it reproduces).
- **`deviceSizes` must not offer a width the sources cannot fill.** 3840 is an
  upscale for 99% of the library (2,051 images: median 697px, p90 1,536, p95
  1,955, only 1% above 3840), Directus clamps to the source width anyway (3840
  returned byte-identical output to 2048 — 1,123,772 bytes both), and on the
  homepage doctor card, a 697×906 PNG, it answers `Transformation timed out`
  after 9.3s while 2048 serves in 1.3s. `next/image` puts the largest candidate
  in the `src` FALLBACK, so that timeout is what any client without srcset
  support gets. Removed; largest is now 2048.
- **Production HAS country-awareness and it is invisible to Google.** Correcting
  an earlier claim that it had none: `src/Context/CountryContext.js` is consumed
  by 14 components and `RegionPicker` offers every country as an origin with
  per-country currency in `mc_currency`. But it is `'use client'` starting at
  `useState('eg')`, and its detection ladder is `?country=` → localStorage →
  cookie → browser locale → timezone — **it never reads `cf-ipcountry`**, which
  Cloudflare already sends and which `src/proxy.js` already uses for consent.
  Measured on one URL at one moment: the server HTML contains exactly one
  currency, `EGP`, one 🇪🇬 flag, and the string `GBP` zero times, while the
  rendered DOM showed `🇬🇧 GBP`. So Googlebot only ever sees the Egyptian
  version, and a non-Egyptian visitor is shown Egypt until hydration.
- **`hreflang` IS declared on production — in the SITEMAP, and I called it missing.**
  The head carries 0 `hreflang` link elements, which is true and was the whole of my
  evidence. The sitemap declares them for **14,177 of 14,177 URLs (100%)**, 109,752
  alternate entries, and correctly: `/ar/partners/prof-dr-ashraf-moharram` declares
  `en`, `ar` and `x-default` only — not all nine — because that provider has just the
  two translations, and pointing at a `noindex` locale would be worse than silence.
  A sitemap is a method Google supports equally to head links. **Target must match this,
  not treat it as an opportunity.** The lesson is the recurring one: a grep that finds
  nothing has found nothing *in the place it looked*.
- **Production's provider copy is the bar to clear, not the thing to replace.**
  Median 5,216 visible characters over the ten highest-earning pages (min 3,823,
  max 19,394), and the prose is genuinely specific — a named society, a year, a
  named patient case. **The `h1` is CORRECT** — exactly the entity's name, nothing
  else — and target should copy it; an earlier note here said it concatenated four
  facts, which came from stripping tags and absorbing the sibling `<p>`s. What is
  genuinely wrong: an `h2` repeating the `h1` verbatim, heading levels skipping 1→3
  and 2→4, and a form field label ("ادخل رقم الهاتف") marked up as an `<h3>` sitting
  in the outline directly under the FAQ heading.
  Mobile puts the `h1` at 574px of an 812px viewport, under a portrait photo,
  for visitors who arrived by searching that exact name.

## Target Macrocare — the URL contract, measured against production 2026-09-12

**`node test/production-parity.test.mjs` (Frontbase) is the no-drop gate.** It takes
every url production's own sitemap publishes — 14,177 — and asks this build for each,
`redirect: 'manual'`, grouped by shape. 301/308 passes, 302/307 fails (a temporary
redirect passes no ranking), 404 fails. It found the whole list below; nothing else
here could, because every other gate samples **this build's** sitemap and so can only
see what target already knows about.

- **THE URL SEGMENT IS NOT THE LANGUAGE KEY** (migration 0196). `languages.code` is
  BCP-47 (`ar-SA`) and stays so — it is what a translation is keyed on. `url_segment`
  is what the world addresses: `/ar`. Frontbase used the code for the path, the
  hreflang AND `<html lang>`, so every indexed url disagreed with the page Google
  holds, behind a **307** which passes no ranking at all. Production serves `/ar`,
  declares `hreflang="ar"` on all 14,177 urls plus x-default, and renders
  `<html lang="ar" dir="rtl">`. `localesOf().codes` now returns segments — every
  caller of it is url-facing — and `localeTag()` converts at the few places a locale
  reaches a query. Translation maps in the model are re-keyed at load, because
  `nameOf` is a plain property lookup whose miss is SILENT (the Arabic page renders
  English headings with nothing wrong anywhere else).
- **ROUTING A KIND IS TWO FACTS.** The kernel says a kind CAN have a page
  (`has_page` + `url_prefix`); `channel_kinds` says a channel DOES publish one. 0197
  set the first for `country` and every url still 404'd. 0201 adds the second and
  makes it an exception on every migration: a kind routed in the kernel that no
  published channel serves is a whole section that exists everywhere except where a
  visitor is.
- **A SAMPLE CAN AGREE WITH A CONCLUSION IT NEVER TESTED.** I reported countries
  working on a sweep that scored `/{locale}/destinations/{slug}` 16 of 16. All
  sixteen were governorates; 25 of the 277 urls in that shape are countries.
  `neutrality.test.mjs` caught it from the other side ("no channel publishes
  country").
- **`entities.url_path` IS THE URL, DERIVED AND UNIQUE** (0197). It was computed at
  five call sites — card, canonical, breadcrumb, sitemap, JSON-LD node — which is the
  shape this repo has paid for twice. Now one column from `rebuild_url_paths()`,
  1,479,827 of them, with a UNIQUE index among published rows. That index replaced
  `kinds_one_route_per_slot`, which was a PROXY for it: counting kinds guarantees one
  page per url without being able to see one, and it was stronger than the truth —
  production serves `/destinations/egypt` and `/destinations/cairo` from one prefix,
  and the proxy made `country` unroutable, costing ~570 urls.
- **URLS ARE FLAT ON PURPOSE.** Production nests `/treatments/{category}/{item}`
  (1,584 urls with diagnostics and services). A nested url MOVES when an item is
  recategorised, and 50,943 treatments are in draft. `route_redirects` carries the old
  shape — 1,663 rows, derived from source records, resolving to an ENTITY so a
  redirect follows the thing rather than becoming a 301 into a 404.
- **`/partners/` IS NOT RENAMED TO MATCH PRODUCTION.** It is true of the 310 partners
  production publishes and false of the 413,756 published here — public map records
  with no relationship to anybody. Redirected, not adopted.
- **EVERY 404 EXIT MUST ASK WHETHER THE ADDRESS MOVED.** The resolver's `not_found` is
  one exit of four: a two-segment path resolves to a FACET route and 404s inside that
  branch, an unknown slug 404s in the detail branch — and those are exactly the shapes
  the old site published. With the check in one place, 1,133 declared redirects
  produced two working ones.
- **SLUG CASING IS FIXED IN THE RESOLVER.** Production publishes
  `/en/advisory/team/ABDALLAH-EBID`; target 404'd it while serving the lowercase
  spelling. Ten of its twelve advisory urls were unreachable for that alone. Never with
  a redirect — Next matches a redirect source case-insensitively, so it loops.
- **Next RESERVES `/sitemap.xml` and then 404s it once chunked.** A route there is
  refused at build time ("Conflicting route and metadata"), while `generateSitemaps`
  serves only `/sitemap/<n>.xml`. robots.txt named an address nothing served. Both
  routes are hand-written now, which also buys `<image:image>` — production names
  11,797 images in its sitemap and target named none.

## Target Macrocare — where the URL contract stands (2026-09-12)

**`earning-urls` is GREEN — all 187 urls that produced a real enquiry resolve,
keep their name and can show a thumbnail. `production-parity` at 100 per shape is
99.72% (1,411 of 1,415), and all four failures are production's own data errors.**

**THE SAMPLE SIZE IS PART OF THE MEASUREMENT.** At 24 per shape parity read 100%;
the full 14,177 read 83.95%. Neither was wrong about what it measured — a 24-draw
from a 7,301-url shape simply cannot see 1,749 failures. Do not quote a sampled
figure as coverage.

**AND CONCURRENCY IS PART OF IT TOO.** The same full sweep at concurrency 8 reported
2,276 lost and at concurrency 4 reported 11,180 — the second because DIRECTUS FELL
OVER partway (11,176 of those 11,180 were "no answer", and it was sitting at 130% CPU
when checked). At concurrency 2–3 with a settled server there are no 500s at all.
A single-container Directus cannot serve a cold full-corpus crawl; in production
that is a CDN and ISR question, but never read a parity number taken under load.

The four that remain:
- `/areas/al-zahra/*`, `/destinations/jeddah/*` — ALL trace to ONE row.
  `saudi-german-health-jeddah` states district `al-zahra` (whose parent is Cairo)
  and governorate `jeddah`; the contradiction guard leaves it UNPLACED, so both
  places are empty. Production publishes a Jeddah hospital in a Cairo district.
  This is one of the eight contradictory addresses already listed under open
  items, and the fix is in production's CMS, not here.
- `/ar/blog/Protect%20Your%20Spine:%20Essential...` — that post's slug in
  production's CMS is its own title, spaces and colon included. `as_slug()`
  repaired it here (0197); production publishes a url that was never a url.

How each shape is served — this is the contract, and it is deliberate:

| production shape | target |
|---|---|
| `/{locale}/...` | **served at the same path**; the locale is the url SEGMENT (`/ar`), never the BCP-47 code |
| `/partners/{slug}` | 301 to `/providers/` or `/doctors/` — `partners` is true of 310 rows and false of 413,756 |
| `/treatments/{cat}/{item}` and diagnostics/services | 301 to the FLAT url — a nested url moves when an item is recategorised, and 50,943 treatments are in draft |
| `/{prefix}/{cat}/diseases/{item}` | 301 — two url generations old, not in production's sitemap, and two of them earned enquiries |
| `/at-home/{city}[/{item}]` | 301 to the place page — a delivery mode is a filter, not a path |
| `/advisory`, `/request-join-partner` | 301 to the page that carries the same thing |
| `/about`, `/faq`, `/join-as-partner`, `/request-quotation`, `/app` | **real pages**, nine locales, migrated from the web repo's locale files |

1,942 redirect rows, all derived from source records, all resolving to an ENTITY
where one exists so a redirect follows the thing rather than becoming a 301 into
a 404.

**Run `PARITY_FULL=1` before a cutover.** The gate samples 24 per shape by
default because half an hour is how long a gate survives before being commented
out — but the full sweep is the only thing that has ever put this server under
sustained concurrent load, and that is how the country cross-cut's 30-second
timeout was found.

## Target Macrocare — what the corpus was missing, and how it stayed invisible

- **A FIELD NOT IN `source_collections.read_selection` IS INVISIBLE TO THE WHOLE
  KERNEL**, and indistinguishable from a source that does not have it. The collection
  reads, the rows arrive, the hashes match. `npm run gate:source-fields`
  (`check-source-fields.mjs`) compares every declared Directus collection's selection
  against `/fields/<collection>` and lists what was never asked for. It is ADVISORY —
  most omissions are correct (sort orders, editor metadata, PII deliberately not
  carried) and a gate that failed on those would be switched off. Found on its first
  run: `catalog.delivery_modes` (0 of 273 records had it; 27 items declare a mode and
  9 are the `home` items driving 369 `/at-home/` urls), `partners.logo` (365),
  `partners.website` (21), `specialties.image` (56 of 56) and `specialties.parent` (29).
- **PRODUCTION RENDERS `partners.logo`, AND THE KERNEL WAS CARRYING THE OTHER ONE.**
  Every partner with a logo has two: `partners.logo` and a `partners_files` entry. On
  the live page for shifa-specialized-hospital-al-shorouk the first appears 25 times
  and the second ZERO. Not a missing image — a DIFFERENT image, on the page type nine
  of the ten enquiry-producing pages belong to, and no count could see it: media had
  rows, pages had pictures, every coverage assertion passed. 0 of 365 `partners.logo`
  values had a media row. Fixed in 0202; the gallery logo is demoted, not deleted.
- **A FIELD-LEVEL 403 IS NOT THE HOST REFUSING US.** Directus answers FORBIDDEN for
  both. Adding `seo.title` to the partners selection — the wrong name, that text lives
  in `seo_translations` — made every partners request 403 and `read-source.mjs` set a
  **48-hour** cooling-off on a collection answering perfectly to a corrected query.
  The same shape once cost twelve hours over a `sort=id`. The body names the field
  when it is ours; no backoff is set for that now, and the summary says "read NOTHING,
  not a smaller corpus" because one forbidden field rejects the whole query.
- **A FILENAME PAST 255 BYTES FAILS AS A 503.** Five partner logos refused with
  `Service "files" is unavailable`, which reads like storage being down. Their
  `filename_download` is a whole biography in Arabic — two to three bytes a character.
  `import-media.mjs` truncates by BYTES on a character boundary and keeps the
  extension (an extensionless name is stored as octet-stream and served full-size for
  ever). The stack trace pointed at `DriverLocal.delete`, three steps from the cause.
- **189 PUBLISHED TREATMENTS HAD ZERO OUTBOUND EDGES.** No treatment was linked to a
  category anywhere — no column, no junction, no relation — so
  `/en/treatments/orthopedics-and-joint-care` rendered 3,590 characters and linked to
  none of its procedures. `catalog.category` was in the source records all along (197
  of 199). 0203 adds a COLUMN (an item has exactly one category; a junction would
  model a many-to-many that does not exist), DECLARES the relation — `rebuild_entity_edges`
  builds from `fk_column`, so an undeclared column is one nobody traverses — and 0204
  applies the soft-404 rule this kernel already had for facility types: 46 published
  categories became 15, with 0 listing nothing. Production publishes 13.

## Target Macrocare — rendering, RTL and load

- **`left: -9999px` MAKES EVERY RTL PAGE SCROLL SIDEWAYS.** Measured on
  `/ar/providers/saudi-german-hospital-alexandria` at 375px: the document was
  **10,374px** wide — 9,999 plus the viewport, exactly — against 375 for the same page
  in English. In LTR that offset is off the left edge, which is not scrollable; in RTL
  the inline axis is mirrored and the document grows to reach it. Two rules did it, the
  skip link and the form honeypot. It renders nothing, shifts nothing, every element
  measures correctly — only the document is wide, so a screenshot cannot show it.
  Hide by CLIPPING to a 1px box. `quality.test.mjs` now fails on any negative physical
  offset over 1000px.
- **ONE QUERY FOR A HIERARCHY, NOT ONE PER LEVEL.** A cross-cut walks a place tree, and
  walking it a level at a time made the country pages four to five sequential
  round-trips deep. Under twelve concurrent requests
  `/en/destinations/egypt/neonatal-care` answered **500 after 30s** having taken 1.3s
  idle: the client's 15s timeout fires and a degrading read becomes a rendered error.
  The data was never the problem — the whole place tree is 393 rows with 144 parent
  links. Fetch every same-table edge once, walk in memory. After: 24 requests in 6.0s,
  no 500s. **Only the full parity sweep found this**, because nothing else puts the
  server under concurrent load.
- **A CROSS-CUT IS SYMMETRIC AND ASKING IT ONE WAY ANSWERS HALF THE PAGES.** "Neonatal
  care in Cairo" asked as "which of Cairo's neighbours is a neonatal-care thing" asks
  it of Cairo's DISTRICTS, which are not. Asked the other way it asks which provider of
  neonatal care is in Cairo. Egyptian providers sit in an area (`maadi -> cairo`) and
  Turkish ones on the city itself, which is why Ankara and Riyadh worked while Cairo
  failed 112 of 113. Production parity on that shape: 205 -> 722 of 1,036.
- **A FIELD WHOSE VALUE IS THE TITLE IS THE TITLE, PRINTED TWICE**, and a field LABEL
  is not a heading. `/en/treatments/neonatal-care` rendered an h1 "Neonatal Care", an
  h2 "Name", and a paragraph "Neonatal Care"; the provider page opened with
  `<h2>Description</h2>` over four thousand characters of prose. The first is now
  compared by VALUE (the test `embedHtml` already applies), the second is
  `kinds.body_field`, which five of the kinds that most need it never declared.
  Fourteen do now.
- **Mobile, measured rather than eyeballed**: target's h1 sits at 110px and its lede at
  183px, against production's h1 at 574px. A visitor who searched a hospital by name
  sees that name without scrolling.

## Moving this work to another machine (2026-09-17)

**The procedure is `corebase/docs/HANDOVER.md`** — measured, not estimated, and
it travels with a clone of corebase. What it records, in short:

- **The three repos must be SIBLINGS.** `import-static-pages.mjs` and
  `import-page-media.mjs` reach the web repo as `join(repo,'..','macrocare-next')`
  and read its `locales/*.json`, `contact.js`, `socialLinks.js`, `config.js` and
  `public/images` AS A SOURCE. A different layout makes the static pages, the
  operator's contact plane and the page media unbuildable.
- **The corpus is 17 GB and travels as a 1.7 GB dump** (`pg_dump -Fc`, ten to one
  on JSONB), in the gitignored `instance/handover/` beside a SHA-256. It was
  verified by decompressing **every data block** (`pg_restore -f /dev/null`, zero
  stderr) — `pg_dump` exiting 0 proves nothing, a truncated archive exits 0 too.
  Rebuilding instead is not an option worth weighing: eight ingest runs over
  crawled, rate-limited, mutable sources would not reproduce this corpus.
- **`instance/uploads` is a BIND MOUNT** — 1.2 GB, 5,774 files — so a database
  dump does not contain the media and a restore alone leaves every picture 404.
- **The dump carries all 33 `directus_*` tables**, so the adopted registry and the
  anonymous grants travel; `adopt` and `access` are not part of bringing a machine
  up.
- **Two secrets, and only one is needed to run anything:** `corebase/.env`'s
  `DIRECTUS_LICENSE_KEY` (without it Directus enforces 25 collections against this
  kernel's 63 and the stack does not come up usable), and the Keychain's
  `macrocare-directus` token, which only `read-source.mjs` needs.
- **Both artefacts hold migrated production PII** — 2,412 enquiries, 646 patients,
  218 bookings, 154 records, 337 scans. `instance/` is gitignored for that reason.

**AND 24 MACROCARE DOCUMENTS EXISTED ONLY ON ONE MACHINE, INCLUDING TWO THAT
TRACKED FILES POINT AT.** Found while preparing the move: 5,554 lines untracked
and unpushed beside the 24 already committed — `SSR-FAILURE-FINDING.md`, which
this file cites by name, and `RESUME-STATE.md`, which the session memory cites.
A clone would have arrived with the pointers and not the pages, which is the
worst shape a note can take: present, cited, and absent. Committed by explicit
path — **never `git add -A` in that repo**, it is rooted at the home directory
and 572 of its files are untracked, some of them credentials.

**The notes live in the wrong repository and that is worth fixing.** `CLAUDE.md`
and the 47 Macrocare documents are under `Claude Projects/Macrocare/` in
`h-khalid-h/Autokkeep-AI`, a repo about a different product that happens to be
rooted at a home directory. Until they are split out, that is the fourth clone a
new machine needs.

**THE CORPUS NOW TRAVELS ON A PRIVATE RELEASE, AND THE RESTORE FETCHES IT
ITSELF** (2026-09-17, corebase 50ecd95). `handover-2026-09-17` on
`h-khalid-h/corebase` carries `corebase.dump` (1,868,821,015 B), `uploads.tar`
(1,324,016,128 B) and `SHA256SUMS.txt`; `core/scripts/restore-handover.sh` takes
no argument now and downloads into `~/corebase-handover`. Hassan chose this over
an encrypted asset and over a manual copy, after being told plainly that it means
readable patient data on GitHub's servers, visible to anyone with access to the
repository, and that deleting the release later does not guarantee removal from
GitHub's backups. **The repo was re-checked `PRIVATE` immediately before
publishing**, because that check is the only thing standing between this and a
public disclosure.
- **`gh release create … | tail -4` REPORTED EXIT 0 FOR A FAILED UPLOAD.** The
  create died on `dial tcp: lookup uploads.github.com: no such host` and its own
  draft cleanup then timed out, leaving a stranded draft holding only the sums
  file — and the task reported success, because a pipeline's status is the last
  command's. This file already records it as `| grep` and as `| tail`; **third
  instance**, same hand. Redirect to a file and read `$?`, and note
  `${PIPESTATUS[0]}` is bash — this shell is zsh, where it is `$pipestatus[1]`.
- **A DRAFT RELEASE IS NOT FETCHABLE BY `gh release download <tag>`**, so the
  documented one-liner only works once the draft is published — and publishing is
  what creates the tag (`refs/tags/handover-2026-09-17` → b038152).
- **`shasum -a 256 -c SHA256SUMS.txt` FAILS THE WHOLE CHECK ON ONE MISSING
  FILE**, and the Perl implementation macOS ships has no `--ignore-missing`. So
  the obvious one-liner aborts the restore on any re-run, once `uploads.tar` has
  been unpacked and deleted. Verified file by file now, with the failure carried
  in a flag: a missing tar is a skip, a corrupt dump still fails, and **every
  file is checked before it gives up**, so the operator learns which one is bad
  rather than only that something is.
- **macOS SHIPS BASH 3.2.57, WHERE AN `ERR` TRAP DOES NOT FIRE FOR A FAILING
  PIPELINE INSIDE A LOOP — NOT EVEN WITH `set -E`.** My first attempt printed
  recovery advice from a trap and the advice never appeared; `set -e` exited
  silently. Measured both ways before replacing it. The reason is written beside
  the flag, because on a machine with bash 5 the flag reads as needless
  defensiveness and somebody would tidy it back into a trap.
- **AND MY OWN TEST HARNESS DISABLED THE THING IT WAS TESTING.** Calling the
  verification in `verify "$dir" && echo NOT CAUGHT || echo caught` suspends
  `set -e` for the whole function, so a corrupt dump read as "NOT CAUGHT" when
  the real script exits 1. **A check invoked in a condition context is not the
  check the script runs**; re-tested by running the real lines as their own
  script.
- **A ONE-OFF THROUGHPUT SAMPLE IS NOT A RATE.** I measured 0.4 MiB/s, quoted a
  19-minute ETA from it, and the dump took 64 minutes — the link ran at 0.4 and
  later 0.8 MiB/s, because the machine is on a phone hotspot (`172.20.10.x`,
  which is also why DNS failed at the start). Report the sample as a sample.
- **`pgrep -f` WOULD HAVE MATCHED THE WATCHER AGAIN**; the poll loops find the
  uploader with `ps -Ao pid,command | awk '/[r]elease upload/'`, where the
  bracket stops the pattern matching its own argv.

## Known open items (not yet done)

- **The mobile P0 cross-patient READ leak is CLOSED; the CREATE side is not** (verified against
  live production 2026-09-10). `junction_directus_users_chronic_diseases` read/update/delete/share
  on policy `1ebb860b` (Patient) are filtered to `$CURRENT_USER` + relatives, and
  `bookings_medical_records` read now carries the filter as well. The unfiltered rows that remain
  on those collections belong to policy `87b614e0`, which is **Administrator** (staff console,
  `app_access=true`) — expected, not a hole. What was never applied is the create restriction:
  on BOTH collections Patient `create` has `permissions: none` AND `validation: none`, so nothing
  constrains which `directus_users_id` a new row names. That is a write-integrity gap (a false
  chronic-disease entry on someone else's record), not an exfiltration path, and it needs another
  user's uuid to exploit.
  **Do not "just add the validation" without testing the app.** The app writes chronic diseases as
  a NESTED relational payload on the user record — `lib/models/medicalProfileModel.dart:53` sends
  `chronic_diseases: {...}` and lets Directus set the junction FK — so a validation rule requiring
  `directus_users_id` in the payload can reject the app's own save path and break "save medical
  profile" for every patient. Restricting the writable FIELD list is the likelier correct shape,
  and it needs a device test either way.

- **TWO production partners have CONTRADICTORY addresses — down from eight** (re-measured
  read-only against all 788 published partners on 2026-09-13): `saudi-german-health-jeddah`
  (district Al Zahra of Cairo, governorate Jeddah; no Al Zahra exists under Jeddah, so the
  fix is `district: null`) and `prof-dr-ehab-el-refai` (district Dokki filed under Cairo,
  governorate Giza; production also holds a published Dokki under Giza, `a8ae1240-…`, which
  is the right one). The exact PATCH payloads, commands and rollbacks are in
  `Macrocare-Address-Corrections.md`. **Applied 2026-09-14 with Hassan's go-ahead** — two
  PATCHes, HTTP 200, read back as sent, rollbacks beside the payloads. **The revalidate
  Flow does not watch `addresses`**, so an address edit reaches visitors only when the
  1–6h fetch cache expires (the live Jeddah page still read "Al Zahra" after the write);
  adding `addresses` to the Flow's 21 collections needs its own go-ahead. The corpus was
  re-read with `--only partners` (the kernel reads `address.district` through the partner
  record) and the fifth ingest started so the two providers land in Jeddah and Giza.
- ~250 unused (non-fabricated) locale keys remain (FAQ/Validation/Common resolve keys dynamically,
  so static pruning is unsafe).
- **No staging for the production stack.** The `macrocare-frontend/dev` EasyPanel service tracks
  the `dev` branch, but its frontend and backend are on *different* infrastructure — it is not a
  production mirror. Leave it alone. CI (144 tests + build + smoke) is the only gate before
  visitors. The lockfile is committed on purpose, see `.gitignore`.
- Per-country WhatsApp numbers: currently all route to the one verified EG line (placeholders removed).
- Treatment x destination pages have no pagination (`limit=-1`) — measured 2026-08-16: the
  worst catalog item has 98 offerings TOTAL across all destinations, so per-combo pages render
  well under 100 rows. Not worth building until a combo approaches ~200 rows.
- EasyPanel builds with **nixpacks 1.34.1**, which picks a Node *major* from a pinned nixpkgs —
  so `.nvmrc` and `engines.node` are both ignored, and production sits on 22.11. Raising it needs
  `NIXPACKS_NODE_VERSION` on the service; the `jsdom` override already makes it unnecessary.

## Six page types once failed to server-render — FIXED 2026-08-03, see `SSR-FAILURE-FINDING.md`
Partner detail, treatment detail, treatment category, destination detail, terms and privacy threw
`ERR_REQUIRE_ESM` at render time in production only: production ran Node 22.11, and jsdom 29 (via
`isomorphic-dompurify` → `HtmlContentRenderer`) needs `require(esm)`, which landed in 22.12. The
route-level `loading.jsx` preloaders turned that 500 into a 200 containing only a spinner, so the
pages reached visitors by client-side rendering alone and every gate stayed green. Fixed with
`"overrides": { "jsdom": "^26.1.0" }`; the preloaders are gone and re-verified live 2026-08-17 —
all six return 200 with real HTML (`h1=1`, `main=1`, 2–9KB of text) and unknown slugs hard-404.
**Do not re-add route-level `loading.jsx` to these routes** — that is what hid the failure. Two
rules survive the fix: a local production build cannot reproduce a production-only Node
difference, and when a route fails server-side behind a 200, Next's `onRequestError` hook plus an
in-memory buffer is the way to read the real stack trace.
- `inbox.locale`, `inbox.source_url`, `inbox.utm` exist AND have write permission granted on the
  public create-policies. Creating a Directus field is only half the job — permissions are
  per-field and explicit field lists do not pick up new fields. Use
  `scripts/directus-lead-fields.py --check`.
- Lead emails are built by `build_lead_email` / `build_ack_email` **Run Script** operations in
  Directus, not by the mail templates. Edit the script, not the template.
  `scripts/directus-email-fix.py --check`.
