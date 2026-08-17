# Wave 18 — giving each Kind its own URL

_Written 2026-08-17, after wave 17 centralised URL construction._

> **STATUS: SHIPPED for `diagnostic` on 2026-08-17.** 16 indexable diagnostics moved to
> `/diagnostics/{category}/{item}`; the old `/treatments/.../diseases/...` URLs 308 to them.
> Sitemap 12,987 -> 13,023 (+36 = 4 new category hubs x 9 locales), predicted before the build.
> Verified live: old URL 308s, new item and category pages 200, treatment pages untouched, and
> the section heading now reads "Diagnostics" / "الفحوصات التشخيصية" from
> `catalog_kinds.plural_name` instead of the hardcoded word "Treatments".
>
> **`service` is deliberately NOT migrated.** It has a `route_prefix` in Directus but no route,
> and `tests/catalogUrl.test.js` now pins it to the treatments fallback — that assertion is the
> guard against a half-migration. Same for `medication`, `device`, `product`, `property`.
>
> The remaining idea, from the owner: drop the legacy `/diseases/` segment from treatment URLs
> too (`/treatments/{category}/{item}`). Same one-line mechanism, now proven end to end — but
> ~1,449 URLs against this wave's 16, so it is its own wave, after diagnostics settles in
> Search Console._

## Why this is a real problem, not a tidiness exercise

Directus already knows a blood test is a `diagnostic`. The website does not act on it:

```
/en/treatments/advanced-diagnostics/diseases/blood-tests
```

The word **treatments** is in the URL, the canonical tag, the sitemap entry and every
internal link of a lab test. 35 published, website-visible items are in this position
(27 `diagnostic`, 8 `service`). Two more Kinds — `medication` (10 items) and `device`
(6) — cannot be turned on at all until this is fixed, because turning them on today
would publish medicines at treatment URLs.

The cost is concrete:

- **Keyword mismatch.** Someone searching "blood test price Cairo" lands on a URL whose
  strongest token says "treatments". The URL is a ranking signal and a trust signal in the
  SERP; ours contradicts the page.
- **The ladder stops short.** The location ladder (`/at-home/{city}/{item}`,
  `/areas/{district}/{item}`) already works. The Kind ladder does not exist, so there is no
  `/diagnostics` hub to rank for the category head term.
- **It blocks the pharmacy.** El-Ezaby's 19 linked items are invisible partly because their
  Kinds are off, and their Kinds are off partly because there is nowhere for them to point.

## What wave 17 already put in place

- `src/utils/catalogUrl.js` — the only place a catalog URL is built. All 11 former inline
  templates now call it. Proven byte-identical: 753 real URLs across 3 locales, 0 changed.
- `scripts/check-catalog-routes.mjs` in CI — declaring a prefix without a route fails the
  build. This is what makes the migration safe to do incrementally.
- 12 unit tests, including the "return null rather than emit `/undefined/`" contract.

So the switch itself is one line. Everything below is what has to exist *before* that line
is flipped.

## The migration, per Kind

Do **one Kind at a time**, ship it, verify, then start the next. `diagnostic` first (27
items, the largest and the clearest semantic win), `service` second. Do not batch them.

### 1. Thread `kind` through the list mappers — DONE

The quiet prerequisite, and the reason wave 17 came out byte-identical: mappers carried
`categorySlug` and `slug` but never `kind`, so `catalogItemPath` saw `undefined` and
correctly fell back to `treatments`.

**Done 2026-08-17:**
- Public read on `kind` verified BEFORE any field-list change — `catalog` returns 257 rows
  with and without it; `partners_catalog` returns 2,713 with and without
  `catalog_id.kind`. This check is not optional (see the reminder below).
- `src/utils/entityTreatments.js` — `kind` added to `FIELDS` and to the aggregated entry.
- The item page (`treatments/[treatmentSlug]/diseases/[catalogSlug]/page.jsx`) now fetches
  `kind` and builds **every** URL it emits through the builder: canonical, breadcrumb,
  MedicalProcedure schema, AggregateOffer schema, the category links, and the
  wrong-category `permanentRedirect`. This was the real blocker — those URLs were
  hardcoded, so a new route would have canonicalised its own pages straight back to
  `/treatments/`. Verified unchanged: canonical and schema URLs identical in en and ar, and
  a wrong-category URL still 308s to the canonical one.

**Done 2026-08-17 (second pass) — step 1 is now COMPLETE.** `topTreatments.js`,
`districts.js`, `deliveryModes.js` and `src/app/api/search/route.js` all carry `kind` on
every item they emit. Still byte-identical: 753 real URLs across 3 locales, 0 changed.

Two things worth knowing before touching these again:

- **Directus returns `kind` in two shapes.** Ask for `kind` and you get the key as a plain
  string; ask for `kind.slug` and you get `{slug}`. `deliveryModes.js` already relied on the
  string form for its visibility filter, so each mapper normalises
  (`row?.kind?.slug || row?.kind || null`) rather than assuming one shape.
- **Permissions were checked before each field-list change**, per the rule below: `catalog`
  returns 257 rows and `partners_catalog` 2,713 with and without `kind`/`kind.slug`, on both
  the public role and the site token. Counting rows is not enough on its own — also confirm
  the field is *populated*, which is how the search route was verified
  (`blood` → `diagnostic`, `knee` → `treatment`).

Reminder from `CLAUDE.md`: **Directus permissions are per-field; one forbidden field
rejects the entire query.** Adding `kind` to a field list can silently return 0 rows if the
public role lacks read on it. Verify each query returns its previous row count immediately
after the field is added — a `date_updated` denial once removed 3,096 URLs from the sitemap.

### 2. Build the route — ITEM ROUTE DONE (2026-08-17, commit e0883be)

**Done and live, deliberately inert:**
- `src/Components/Catalog/CatalogItemPage.jsx` — the 439-line item page, now exporting
  `buildCatalogItemMetadata({locale, catalogSlug})` and
  `CatalogItemPage({locale, categorySlug, catalogSlug, routePrefix})`.
- Both routes are thin wrappers differing only in the prefix they pass:
  `/treatments/{category}/diseases/{slug}` and `/diagnostics/{category}/{slug}`.
- The redirect guard now covers the route PREFIX as well as the category segment. Both
  conditions resolve through `catalogItemPath`, so they cannot disagree on a destination
  or ping-pong.
- Verified ON PRODUCTION: treatment item 200 · diagnostic at its old URL 200 ·
  `/en/diagnostics/advanced-diagnostics/blood-tests` **308** to the treatment URL ·
  wrong category **308**. Zero URLs moved.

Gotcha for the next edit in that file: `utils/Seo.js` lives at the REPO ROOT, so the `@/`
alias (which points at `src/utils`) does not resolve it. The extraction broke the build on
exactly this.

### 2b. The category page — NEXT, and it is what gates the flip

`/diagnostics/{category}` must exist before the map flips, because a diagnostic's breadcrumb
resolves there; without it all 27 moved items get a 404 breadcrumb.

`src/app/[locale]/treatments/[treatmentSlug]/page.jsx` (208 lines) needs the same extraction.
Specifics found:
- Lines 90, 91 and 98 hardcode `/treatments/...` for the breadcrumb and the
  MedicalWebPage schema `url`. These must go through `catalogCategoryPath`/
  `catalogCategoryPathNoLocale` or the /diagnostics page will canonicalise itself back.
- Cache key is `['treatment-detail-v2', locale, treatmentSlug]`, window 21600s. Any query
  change needs v3.
- **Kind filtering is the real design question.** Categories are shared across Kinds by
  design (`categories_kinds` M2M), so `advanced-diagnostics` holds 23 diagnostics, 1 service
  and 1 treatment. Rendering the same list under both prefixes is duplicate content. The
  page must filter its children to the Kind of the prefix it is mounted under, and
  canonicalise to itself.
- The Navbar mega-menu fetch filters categories to
  `filter[kinds][catalog_kinds_slug][_eq]=treatment` — a /diagnostics hub needs the
  equivalent for its own Kind.

### 2c. Then flip the map

One line in `catalogUrl.js`: `diagnostic: 'diagnostics'`. Expect exactly **27 URLs to change
shape per locale** and the sitemap TOTAL to stay at **12,987**. `tests/catalogUrl.test.js`
currently asserts diagnostic falls back to treatments and must be updated in the same commit.
Smoke fixtures to add: a /diagnostics item rendering 200 with content, the category page, and
an old treatment URL asserted to return **308** (permanentRedirect emits 308, not 301).

### 3. Reference — the original route plan

`src/app/[locale]/diagnostics/[categorySlug]/[catalogSlug]/page.jsx` plus
`src/app/[locale]/diagnostics/[categorySlug]/page.jsx` (category listing) and
`src/app/[locale]/diagnostics/page.jsx` (the hub).

Follow the established two-export component pattern already used by
`src/Components/DeliveryMode/ModeCityItemPage.jsx` — `buildXMetadata` and the page
component in one shared module, with thin route files. That pattern exists here precisely
so a second route shape can reuse a page body.

**Do not add a route-level `loading.jsx`.** That is what masked the six-page-type SSR
failure as a 200-with-a-spinner for weeks.

The item page body needs Kind-conditional UI. `catalog_kinds` already carries the flags for
this — use them rather than inventing per-Kind branches:
- `has_clinical_content` — symptoms/diagnosis tabs (false for a diagnostic).
- `has_min_days` — the "minimum stay" line, meaningless for a lab test.
- `price_model` — a diagnostic has a *price*, not a "starting from" range.
- `has_provider_listing` — the providers rail.

### 3. Redirect the old URLs

The 35 URLs are indexed. They must 301, not 404.

Do it **data-driven, not as a static list**: in the existing treatment item page, after the
item is resolved, if its `kind` no longer maps to `treatments`, call `permanentRedirect()`
to the canonical path. The mechanism is already there —
`treatments/[treatmentSlug]/diseases/[catalogSlug]/page.jsx:135` does exactly this for
canonical category slugs. This means no list to maintain and no chance of drift.

Two traps:
- **Never express this as a `next.config` redirect.** Next matches redirect sources
  case-insensitively; a case-only redirect points at itself and loops. That took a
  destination page down once.
- **Order matters with the cache.** A cached miss is a 404 you cannot undo without a
  deploy (`unstable_cache`, up to 6h). Change the data first, request the new URL second.
  If `/api/revalidate` has been switched on by then, use it instead of waiting.

### 4. Sitemap and verification

`catalogItemPathNoLocale` already feeds the sitemap, so the entries move automatically once
the map flips — which is exactly why the count must be checked.

Gate the ship on all of these, in order:
1. `node scripts/check-catalog-routes.mjs` — passes only once the route directory exists.
2. `npm test` — add cases asserting `diagnostic` now maps to `diagnostics`, and update the
   existing test that currently asserts the fallback.
3. Build with `env NODE_ENV=production APP_ENVIRONMENT=production` — the sitemap is baked at
   BUILD time and ships empty without it.
4. **Sitemap set diff, not just the count.** Expect exactly 27 URLs to change shape per
   locale and the total to stay at 12,987. A changed total means something was dropped.
5. Add smoke fixtures with `mustMatch`, not bare paths: one `/en/diagnostics/...` item that
   renders 200 with real content, the category page, and an old
   `/en/treatments/.../diseases/blood-tests` URL asserted to return **301**. A 404 fixture
   does not exercise a page's render path.
6. After deploy, confirm live: old URL 301s, new URL 200s with `h1=1` and real text, and
   Google's view via `/sitemap.xml`.

### 5. Then, and only then, the pharmacy

With `/medications/...` routed, El-Ezaby becomes reachable — but note **two independent
gates** hide those items today, and the Kind flip only clears one:

1. `entityTreatments.js:183` and `:196` — the unpriced "also offered" chips filter on
   `catalog_id.kind.is_website_visible`, server-side and again per row.
2. `entityTreatments.js:38` — the priced rail rejects on `!(price > 0)` or a missing
   category, and never requests `kind` at all.

So a pharmacy page needs a Kind flip **and** a route **and** real prices on
`partners_catalog`. The third is a commercial input, not an engineering one.

## Sequencing note

This wave moves 35 indexed URLs. They move once. Do it while the catalogue is 257 items,
not later when it is thousands — the cost of this migration grows with every item published
under the wrong prefix, and 10 medicines are already waiting behind it.
