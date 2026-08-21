# Macrocare — project working notes (Claude Code)

Working directory: `/Users/hkhalid/Claude Projects/Macrocare`. The Next.js app lives in
the **`macrocare-next/`** subfolder (a clone of `github.com/MacrocareAI/macrocare-next`).
The deliverable docs (`Macrocare-*.md`, `Country-Aware-*.md`) live here in the parent folder.

## Repo & branches
- Remote `origin` → `MacrocareAI/macrocare-next`. `gh` is authed as `h-khalid-h`.
- **`main` AUTO-DEPLOYS to production** via self-hosted EasyPanel (`host.datac.com/projects/macrocare`)
  on every push. There is **no CI or staging gate**. Never push to `main` without explicit
  confirmation; run `npm run build` locally first.
- **`country-aware`** is the canonical base branch for new frontend work (the intended next
  production line).
- **`feature/top-treatments-all-in`** (off `country-aware`, pushed) is the current PR: the
  country-aware all-in "Top Treatments" homepage section + a large hardening/quality sweep
  (real fonts, owned imagery, proper dark mode, SEO fallbacks, fabrication removal, API
  hardening). `npm run build` passes. Open the PR against `country-aware`.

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
    `c70fba51-6e86-4fd7-9d06-a94c1d78e1a8`, active) fires on create/update/delete across 21
    collections and POSTs one subtree call: `{"paths":[{"path":"/[locale]","type":"layout"}]}`.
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
- **EasyPanel's push-triggered auto-deploy is NOT reliable — verify, and fall back to the
  webhook.** On 2026-08-17 two separate pushes to `main` (both green in CI) left production
  serving the previous commit for ~35 minutes with no deploy started. `POST` to the documented
  deploy webhook
  `http://34.18.125.16:3000/api/deploy/f2a32c31b535238c038bd70bebad339287168e65ad2cf949`
  returned 200 and the new commit was live minutes later. So a push is not a deploy: always
  poll `/api/health` for the commit, and fire the webhook if it has not moved. (The tRPC API at
  `http://34.18.125.16:3000/api/trpc/...` needs a session token and 401s without one, so the
  webhook is the only unauthenticated lever.) During the container swap `/api/health` briefly
  returns an EMPTY body rather than JSON — parse defensively, an empty read is not a failure.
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
- **Polymorphic children have no FK, so nothing cascades.** `cb_media` and `cb_placements`
  address subjects by (collection, id). Reloading the graph without wiping them orphans
  every row AND makes enrichment insert a second full set — a duplicated gallery attached
  to nothing, reported by nothing. Both are in `RESET_ORDER`; the cost is that re-running
  the migration DISCARDS curation, which is correct only while legacy is the source of truth.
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
- **Re-ingestion is destructive and the damage is silent.** It wipes and reloads
  entities with NEW ids, orphaning everything keyed to them: projections go stale
  (so `derive-reality` finds nothing to learn), media links vanish, placements
  clear. After ANY ingest re-run: build-projections → ingest-media →
  seed-curation → derive-reality. The conformance gate is what catches a miss.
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

## PRODUCTION DATA IS CORRUPT IN 6 FIELDS — awaiting owner sign-off to write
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
  so the new platform is clean. **The production rows are unchanged** — fixing them is a
  write to the live CMS and needs Hassan's explicit go-ahead.

## Known open items (not yet done)
- **8 production partners have CONTRADICTORY addresses** (address.district belongs to a
  different governorate than address.governorate — all four Saudi German hospitals,
  alfa-cure-oncology-center, dr-mohamed-samir-qasim, prof-dr-mirvat-matar,
  prof-dr-ahmed-el-nouri). Production's /areas surface publishes ~310 URLs listing these
  providers on wrong-city district pages. Fix the address rows in Directus; the Corebase
  migration already refuses the bad links (logs each on every run).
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
