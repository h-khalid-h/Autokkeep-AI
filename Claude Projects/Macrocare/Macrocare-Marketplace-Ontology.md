# Macrocare — marketplace ontology, final

Supersedes the data-model documents where they conflict. Built from the **full
admin schema** (105 collections, 832 fields, 283 relations — dumped, not
probed), simulated against three candidate designs, then partially **executed**
(§6). Everything else is staged with its mechanism.

---

## 0. Ground truth correction

Every earlier inventory was built through the public token and undercounted
badly. The admin schema shows the platform is much further along than any
document assumed:

| believed missing | actually exists |
|---|---|
| kind registries with behavior flags | `catalog_kinds` carries `route_prefix`, `price_model`, `is_website_visible`, `is_app_visible`, `has_provider_listing/clinical_content/regulatory/inventory/billing_interval/min_days` |
| partner rendering contract | `partner_kinds` carries `is_natural_person`, `has_branches`, `has_catalog`, `has_specialties`, `has_contract` |
| `inbox_kinds` | exists — `care_request` · `general_enquiry` · `partner_application`, with per-kind flags (`has_beneficiary`, `has_clinical_detail`, `has_travel_detail`); `inbox.kind` was already backfilled for all but 33 rows |
| practitioner affiliations | `partners_doctors` junction exists |
| channel model | `channels` (Operation, Website, App, Healsy-archived) + `partners_channels_visible` / `_featured` + `partners.available_on/visible_on/featured_on` |
| alias system | `keywords` + `partners_keywords` |
| patient identity | `relatives` (user, relative, relation), `preferences`, `phone_numbers`, `chronic_diseases`, `medical_records` + junctions |
| offering commerce fields | `partners_catalog` already has `currency`, `price_model`, `billing_interval`, `in_stock`, `stock_qty`, `sku`, `lead_time_days` |
| location marketing | `landmarks` (+`partners_landmarks` with distance/unit) — "near the Pyramids" pages are modeled |
| communities | `communities` + members — the v41 primitive, present |

**The consequence:** this is not a redesign programme. The kind architecture
(built in an earlier session, tasks #62–63) is live and load-bearing — every
frontend query gates on `kind.is_website_visible`, never on a hardcoded slug.
That one fact made today's record migration URL-safe.

---

## 1. The marketplace frame, restated precisely

> **A Party, through a Partner role, offers a catalog Thing at a Place through a
> Channel; another Party — in buyer, payer and beneficiary roles that may all
> differ — acquires it via an Order that freezes the terms; Content and Concepts
> route demand to it.**

Six primitives: **Thing** (catalog × kind) · **Party** (person ⊕ organisation) ·
**Place** (one tree) · **Offering** (partner × thing × terms) · **Order**
(frozen acquisition) · **Concept/Content** (demand side). Everything else is a
registry or a junction.

---

## 2. Simulations

Three candidate architectures were walked through eight concrete scenarios.

**Candidates**
- **A — Kind-registry marketplace** (the current trajectory): typed collections,
  kinds as registry rows with behavior flags, offerings inherit nature from the
  thing.
- **B — Party-role graph**: one `parties` table, one `roles` registry, every
  actor relationship a `party_role(party, role, context)` row. Maximal
  flexibility, everything a join.
- **C — Universal listing EAV**: one `listings` table, all attributes in JSON,
  kinds purely presentational. Maximal dynamism, no schema.

**Scenario battery**
1. Patient books knee replacement in Istanbul (find → compare → quote → book)
2. Hospital chain lists Cairo + Alexandria branches at different prices
3. Investor buys a clinic — **a property sale** (the user's correction)
4. Mixed order: book a procedure *and* buy post-op drugs
5. Employer pays for an employee's treatment (buyer ≠ payer ≠ beneficiary)
6. A doctor owns a clinic and practises at two hospitals (Owner + affiliations)
7. Air-ambulance transfer (a service, not a treatment — the user's example)
8. German visitor and Egyptian visitor hit the same treatment page (locale/SEO)

**Results, compressed**

| scenario | A | B | C |
|---|---|---|---|
| 1 find/compare | ✓ one indexed query | ✓ but 3-join fan-out | ✗ JSON scan, no index |
| 2 branch pricing | ✓ branch-is-partner | ✓ | ✓ |
| 3 property sale | ✓ *with* kind `property` + `seller` | ✓ natively | ✓ untyped |
| 4 mixed order | ✓ order_lines span kinds | ✓ | ✓ |
| 5 buyer≠payer≠beneficiary | **✗ needs party-roles** | ✓ natively | ✗ |
| 6 owner + affiliations | ~ (`partners_doctors` half of it) | ✓ | ✗ |
| 7 service vs treatment | ✓ registry row | ✓ | ~ label only |
| 8 SEO/locale | ✓ typed fields, per-kind schema.org | ~ generic pages | ✗ nothing to mark up |
| Directus admin UX | **✓ native** | ✗ role rows unusable by editors | ✗ JSON blobs |
| 3-client compatibility | **✓ additive path exists** | ✗ every client rewrites | ✗ every client rewrites |
| migration risk | low | **high** | **high** |

**Decision: A, with B's party-role adopted *only* where the actors genuinely
vary — orders and property ownership.** C is rejected outright: a medical
marketplace lives on typed, indexable, schema.org-markable attributes; EAV
destroys all three. B's full graph fails the two constraints that dominate here:
Directus is the admin UI (editors need forms, not role rows) and three deployed
clients need an additive path.

This is also the architecture the platform already chose — four times, per the
abandoned half-migrations — so it has the lowest re-decision risk.

---

## 3. Final kind vocabulary

`catalog_kinds` — **executed state** after today (§6):

| slug | route_prefix | price_model | web | app | rows |
|---|---|---|---|---|---|
| `treatment` | treatments | quote | ✓ | ✓ | 146 |
| `diagnostic` **new** | diagnostics | quote | ✓ | ✓ | 12 |
| `service` **new** | services | quote | ✓ | ✓ | 2 |
| `property` **new** (replaces `listing`, 0-row rename window) | properties | quote | ✓ | ✗ | 0 → 5 on absorption |
| `product` | products | fixed | later | ✗ | 0 |
| `device` | devices | quote | later | ✗ | 0 |
| `subscription` | — | subscription | ✗ | ✓ | 1 |
| `app_service` (label now "Digital Service") | — | fixed | ✗ | ✓ | 18 |
| `meta` | — | none | ✗ | ✗ | 1 → retire |

Deliberate choices:
- **`property`, not `listing`** — your correction, and the data agreed: one
  opportunity row already carried `asset_kind='property'`.
- **`equipment` is not a kind.** Capital equipment for sale (an MRI machine) is
  a `device` offering with `audience=partner`. The identifier regime (UDI,
  regulatory class) is identical; only the buyer differs — and buyer is what
  `audience` is for. A kind must change the *identifier system*, not the
  customer.
- **`plan` is not a kind.** "Plans" are subscription things; `subscription`
  already carries the billing mechanics and the app pins the slug.
- **`app_service` slug survives** (the app pins it); its *label* is now Digital
  Service so the new `service` kind owns the word patients use.

## 4. The property domain — your correction, designed fully

Measured: 5 opportunities, **all with `partner = macrocare (platform)`** — the
platform stands in as seller because owners were never modeled. A parallel type
table (`opportunity_catalog`: asset-sale/rent/investment × project-seeking-*)
duplicates what kinds+categories already do.

**Target:**

```
catalog (kind=property)      the TYPES: clinic, hospital, pharmacy,
                             diagnostic_centre, medical_building, project
offerings                    the INSTANCES: one Istanbul clinic for sale
  partner       → the REAL owner/seller partner (may be unpublished for
                  confidentiality — status=draft hides it; the offering shows
                  "confidential seller" when seller is unpublished)
  catalog_item  → the property type
  price + currency + price_basis='asking'
  intent ∈ sale | rent | investment | seeking_fund | seeking_partner
  attributes    { annual_revenue:{value,currency}, ebitda_margin_pct,
                  licences[], built_area_m2, beds, staff_count }
  place         via the seller partner's address, as everywhere else
```

- `opportunity_catalog`'s six rows collapse into **`intent`** (their real axis)
  plus the property-type catalog rows.
- **Sellers become partner rows** — exactly your instruction. Confidentiality is
  a *status*, not a reason to point every deal at the platform. The platform
  remains the **broker**, which is a role on the deal, not the seller.
- Financial figures are `{value, currency}` pairs (the `amount_usd` lesson).

**Not executed today** — the frontend reads `partners_opportunities` directly,
so this follows the deprecation flow (§7). The `property` kind is live and
waiting.

## 5. Parties and roles — adopted from candidate B, scoped

Where actors vary, model the role, not another column:

```
orders
  buyer        → party      who places
  payer        → party      who pays   (employer, insurer, parent)
  beneficiary  → party      who receives care
offerings (property)
  seller       → partner    who owns/sells
  broker       → partner    the platform, or another agency
```

The patient side already half-exists: `relatives` (user → relative, relation)
*is* the beneficiary shadow model, and the 35 `status='relative'` accounts are
its data. `people`/parties formalisation stays in the staged plan; **orders must
carry all three party pointers from day one** because retrofitting payer onto a
live orders table is the migration that never happens.

Roles that are *stable* stay structural: Doctor is `partner_kinds.practitioner`
+ `partners_doctors` affiliations; Owner is `offerings.seller`. A `roles`
registry for its own sake fails the Directus-editor test.

---

## 6. Executed today (verified live)

| change | verification |
|---|---|
| `diagnostic` kind created (route `diagnostics`, web+app visible, clinical) + en/ar labels | registry row live |
| `service` kind created (route `services`) + en/ar labels | registry row live |
| `app_service` relabeled "Digital Service"/"خدمة رقمية" — slug untouched | labels live |
| `listing` deleted → `property` created (+ en/ar: عقار طبي) — 0 rows, 0 refs, 0 category links, verified before | registry row live |
| **12 items re-kinded** treatment → diagnostic (all of advanced-diagnostics: MRI, CT, PET, colonoscopy, mammography, blood tests, biopsy, genetic, DEXA, ultrasound, checkup, site-clinic) | `/en/…/mri-scan` 200 h1 "MRI Scan"; site search returns it |
| **2 items re-kinded** treatment → service (`air-ambulance-and-medevac` — your example — and `home-imaging-services`) | `/en/…/air-ambulance-and-medevac` 200 |
| `categories_kinds` constraints added: advanced-diagnostics→diagnostic, homecare/medical-assistance→service | future drift is now a query violation |
| 33 null `inbox.kind` backfilled from `form` (care_request/general_enquiry) | 0 nulls remain |

**Why this was safe today:** every frontend filter is
`kind.is_website_visible=true` — grep-verified, no client hardcodes
`kind='treatment'`; detail pages look up by slug with no kind filter; the new
kinds are web-visible so sitemap/search membership is unchanged. Re-kinding
therefore changed classification without moving a single URL — which also
satisfies the ordering rule (reclassify **before** the URL phase, never after).

Catalog now: treatment 146 · app_service 18 · diagnostic 12 · service 2 ·
subscription 1 · property 0 · meta 1.

**2026-08-16 addendum — Properties absorption COMPLETE (staged item 2 done):**

| change | verification |
|---|---|
| Deal detail 500 fixed — `intlLocale` import missing since 677d318 (2 days); smoke's only deal URL was a draft (404s before the body renders) so nothing caught it | prod 200 + h1 + badges, en+ar (d3ace3e) |
| Smoke now gates the PUBLISHED deal (offerings path) + rule: every dynamic page type needs one 200-rendering slug | smoke 25 routes green |
| Web reads offerings ONLY — legacy fallback deleted, cache keys v3, all failure paths throw (never cache a blank/miss); sibling-list blip costs the related section, not a 500 | adversarial review: SAFE; 9/9 locales list+detail 200 (f59c56f) |
| Mirror attributes carry full legacy parity (`asset_kind`, EBITDA margins) | Directus rows patched, badge renders |
| Deprecations #3/#4 → `web_released`; both legacy collections hidden in Studio with editor-facing notes; CI ratchet 0 (any new reference fails the build) | registry + Studio live |
| `/api/health` returns `{commit, builtAt}` stamped at build — deploy verification is now provable, never inferred from chunk hashes/mtimes | prod reports ab0b904, builtAt 06:04Z |

Legacy tables are retired from web but NOT dropped — deletion waits on
app_released + healsy_released (neither client is believed to read them;
verify before flipping).

**2026-08-16 WAVE 2 (user /goal directive) — executed:**
- Kind registry: `medication` + `equipment` + `emergency` created; pre-existing `device` aligned
  (app-visible, fixed price), `product` kept as retail catch-all; 12 kinds resorted operator-logically.
- `delivery_modes` json field on catalog (home|online|facility|onsite) — homecare is a MODE not a type.
- 14 categories (6 medication / 4 device / 4 equipment) en+ar, kind-linked.
- 16 real product items (Panadol…Glucophage, BP monitor…crutches) linked: El-Ezaby 16, Fouda 14; prices null.
- **All 186 catalog rows reviewed one-by-one** (12-agent workflow: 6 classifiers, 2 adversarial
  verifiers, 4 extractors). 22 kind moves approved by BOTH verifiers and EXECUTED (emergency×5,
  diagnostic×9 incl. coronary-angiogram/EP-studies/PGT/sleep-study/cbc/lab-testing/radiology-test,
  treatment×3 (vitamin-drip, physiotherapy, flu-vaccine), service×5). All 7 web-visible mover URLs
  verified 200 after. 13 flag-only rows (dupes: pediatric-dental-care ×2; malformed TAVR name;
  test rows) queued in scratchpad/wave2-plan.json.
- **Mobile app verified kind-agnostic** (MCmobileAPPs@a4b48c7 greps: zero 'kind' dependencies) —
  re-kinding cannot break the app.
- nile-scan-labs prose menu → 11 proper partners_catalog relations (x-ray + interventional-radiology
  created); 243 buried-prose findings across 345 partners saved in scratchpad/wave2-extracts.json (work queue).
- **472 branch child-partners LIVE** (El-Ezaby 462 from their WP API, Fouda 10 from medoc.care;
  name + address/phone in translations.brief; slugs elezaby-*/fouda-*). Branch-aware frontend
  shipped first (381fe45): every partner-listing query excludes children (directory, search,
  sitemap, trust stats, destinations, booking picker, /api/catalogs M2M), child pages 200 +
  noindex,follow, compact branch UI (ICU-plural count, 12 cards, Show all expander, no anchors,
  9 locales). 772650d: deep[branches][_limit]=-1 — Directus caps O2M expansion at 100 by default
  ("100 branches" bug). VERIFIED live: El-Ezaby "462 branches", Fouda "10 branches", child
  noindexed, search/sitemap/trust stats unchanged. Structured addresses (governorate mapping) =
  follow-up.

**2026-08-16 WAVE 3 — buried-prose extraction + Arabic data repair (executed):**
- **INCIDENT FIXED: mangled Arabic.** The cutover copy script passed non-ASCII JSON through
  shell interpolation, stripping backslashes from `م`-style escapes → literal `u0645…`
  text stored in ALL 5 mirror deals' Arabic rows (title/location/summary/inclusions/exclusions).
  The /ar deal page shipped that to visitors for ~9h. Restored every field from the intact
  legacy table; audited every other shell-written table (kind names, 309 category translations,
  207 ar catalog names, 474 branch rows) → **0 other mangled rows**. Hard rule added to
  CLAUDE.md: bilingual writes go via `-d @file` or subprocess argv, then read back and grep
  `u0[0-9a-f]{3}`.
- **931 partner→catalog offerings created from description prose** (222 partners scanned by a
  15-agent workflow; 801 unique fresh links proposed). Verification was deterministic, not
  vibes: every quoted evidence phrase was checked verbatim against the partner's real
  description — **99.3% verified** (795 direct + 5 on finer splitting), 1 dropped
  (shorouk-specialised-hospital-swiss → radiology-test, evidence not present). Every row
  carries `attributes.source='description-prose'` + evidence + confidence + date, so the whole
  wave is auditable and reversible with one filter.
- **27 catalog items created** for services 3+ partners each explicitly named but the catalog
  lacked (echocardiography, ECG, Holter, cardiac stress test, GI endoscopy, spinal
  decompression, discectomy, PCL reconstruction, carpal tunnel release, peripheral nerve
  surgery, breast reconstruction/lift/reduction, hemodialysis, epilepsy surgery, DBS, robotic
  surgery, intravitreal injections, ICSI, micro-TESE, varicocelectomy, ED treatment, penile
  prosthesis, heart failure management, gastric cancer surgery, laser lithotripsy, dental
  fillings) — en+ar names, kind+category assigned; 131 links to the requesting partners.
  Pages verified 200 in en and ar. They are correctly ABSENT from the sitemap until they have
  real descriptions (thin-content gate) — **clinical copy for these 27 is the content backlog**,
  and per project rule it needs the named reviewer, not invented prose.
- Totals now: 2,946 offerings · 231 catalog items · 822 partners (474 children). Production
  verified healthy; no product/branch/search leaks.
- Remaining from the 697 proposals: 394 concepts named by 1–2 partners each (long tail, in
  scratchpad/proposed-new.json) — create on demand, not in bulk.

**2026-08-16 WAVE 4 — Directus operator UX revised to the new ontology (executed):**
- **Per-Kind form conditions extended** to the kinds added in wave 2: brand/model/sku/gtin now
  show for product·device·medication·equipment (were product·device only); regulatory_class/udi
  for device·medication·equipment; warranty for device·equipment; `delivery_modes` hidden on
  property/meta. An operator adding a medication no longer sees a form built for treatments.
- **`partners_catalog.source`** added as a real, filterable field (manual · description-prose ·
  mirror · import) and backfilled: 931 prose rows + 5 legacy mirrors. JSON `attributes` could not
  be filtered in Directus (aggregate on a nested JSON key errors), so provenance had to become a
  first-class column for operators to act on it.
- **13 global bookmarks** created — all verified against live counts, since a preset that looks
  right but filters wrong is worse than none:
  Partners → Main partners (348) · Branches (474) · Draft/needs review (53);
  Offerings → Prose-extracted REVIEW QUEUE (931) · Property deals (5) · Priced (1,965);
  Catalog → Treatments (165) · Diagnostics (26) · Medications & devices (16) · App-only (17) ·
  Property types (6) · Not published;  Inbox → Open leads.
  The partners list was 822 rows of which 474 are branches — this was the single biggest
  operator regression introduced by the branch import, and it is now a one-click filter.
- **Operator-facing collection notes** written on catalog, partners_catalog, catalog_kinds,
  categories, partners, concepts, deprecations — each states the ontology rule an operator
  needs at the moment they are editing (kind drives fields; prices live on offerings; a row with
  Parent is a branch and is deindexed; prose-sourced rows are unreviewed; deletion needs all
  three release flags). Display templates fixed on testimonials/inbox_kinds/partner_kinds.
- **Delivery-mode backfill from delivery-shaped categories**: home-services items (vitamin drip,
  physiotherapy, flu vaccine, radiology test, lab testing) → `home`; out-patient → `facility`.
  14 items now carry a mode. The homecare-services CATEGORY still exists (retiring it moves URLs
  and needs redirects) but is no longer the only way "home" is expressed.
- Production re-verified 200 across en/ar surfaces; the new field reads anonymously (the
  `fields:['*']` grant covers it).

**2026-08-16 WAVE 5 — slug casing (executed, fbffb52 + 3b68e62):**
Five published rows carried capitals (`Immunotherapy`, `El-Ezaby-Pharmacies`,
`Dr-Hossam-El-Baz`, `Dr-Ali-Gaber-El-Abyad`, `Dr-Osama-Taha`), so the lowercase form of a live
URL 404'd while the capitalised one resolved — a duplicate-content pair with one broken half.
Fixed by `utils/slug.normaliseSlug` in the partner, catalog-detail and treatment×destination
pages (**never a redirect** — Next matches redirect sources case-insensitively, so a case-only
redirect loops), plus a raw-slug retry so neither casing 404s during the rename window. Rows
renamed to lowercase; canonical already derives from the row slug, so casings consolidate.
Verified live: all five resolve 200 in BOTH casings; smoke gates both (27 routes).
**Trap discovered and documented:** probing the lowercase URL *before* the rename cached the
404 for the full 6h window (`unstable_cache` caches genuine misses by design). Cleared with a
key bump to `partner-detail-v4`; the ordering rule (change data first, request second) is now
in CLAUDE.md.

**2026-08-16 WAVE 6 — delivery-named categories retired + data-quality sweep (executed):**
- `homecare-services` and `home-services` **archived**; their 8 items moved to the category that
  matches what the item IS (advanced-diagnostics ×3, medical-assistance-services ×2,
  wellness-and-preventive-care ×2, rehabilitation-therapy ×1), with `delivery_modes` carrying the
  where. `categories_kinds` constraints added so the moves cannot drift back.
  **Zero redirects needed**: the catalog route resolves from `:slug` alone and already 308s a
  mismatched category segment to the item's current one (verified against production with a
  deliberately bogus category). The redirect rule shipped in 208b306 was a no-op and was removed —
  dead config that reads as load-bearing is worse than none.
  `instant-consultation` / `out-patient-services` left alone deliberately: app-only, unindexed,
  and arguably describe the encounter rather than its delivery.
- **Data-quality sweep** (whole platform): 0 orphaned offerings · 0 duplicate published catalog
  names · 0 published items missing an Arabic name. Two accepted non-issues: 6 property TYPES have
  no category (they never render category URLs) and 3 published root partners have no governorate
  (one is the Macrocare platform row itself).
- **Currency contract made explicit — the sweep's real find.** All 1,965 priced offerings stored a
  price with `currency = NULL` while the frontend silently assumed `BASE_CURRENCY` (EGP). The
  prices genuinely ARE EGP (median 7,000, range 25–150,000), so nothing was wrong on screen — but
  the first operator to type a USD price would have had it shown ~50× too cheap with nothing
  flagging it. The field now defaults to EGP, offers a currency dropdown, states that exact
  warning in its note, and all 1,965 rows are set explicitly.

**2026-08-16 WAVE 7 — delivery modes made visible (executed, 5923f89):**
The dimension existed in the data but nothing rendered it, so a visitor still could not tell that
lab testing, physiotherapy or imaging are available AT HOME — the exact distinction that replaced
the "homecare" pseudo-category, invisible to the person it was for. Catalog detail now fetches
`delivery_modes` (cache key v6 — stale entries would omit the field) and renders badges beside the
existing provider / destination / min-days row. Unknown values are filtered out rather than
rendered: only the four canonical modes have locale keys and next-intl prints the raw key for
anything else (the same failure mode that leaked `assetKind_*` earlier). `Common.delivery_*` added
to all 9 locales with real translations. Verified live: badge shows on home-imaging-services in
en + ar, absent on items with no mode, zero raw-key leaks.

**2026-08-16 WAVE 8 — long-tail tier 2 (executed): 39 items + 91 links.**
The 55 concepts each named in prose by TWO independent partners were curated then **adversarially
audited before anything was written** — bulk-creating them would have been actively harmful. The
audit rejected 5 and corrected 6 Arabic names:
- `upper-gi-endoscopy` duplicated `gastrointestinal-endoscopy` — created only hours earlier in
  wave 3. Resolution: the LIVE row was renamed to "Upper GI Endoscopy (Gastroscopy)" (colonoscopy
  already covers the lower tract) and the two partners attached to it.
- `urological-cancer-surgery` and `endovascular-neurosurgery` were umbrellas swallowing their own
  specific children in the same batch. Umbrellas dropped; `kidney-cancer-surgery` and
  `bladder-cancer-surgery` created instead, and the neuro partners moved onto
  `brain-aneurysm-embolization`.
- `ambulance-services` was unqualified and semantically contained the live `air-ambulance-and-medevac`
  row — the two would cannibalise each other. Narrowed to `ground-ambulance-services`.
- `hysteroscopy` was sold as a look-and-see scope but classified `treatment`. Narrowed to
  `operative-hysteroscopy`.
- Arabic corrections included `biliary-tract-surgery`, whose term had been built from المرارة
  (gallbladder) rather than the bile ducts — wrong anatomy, invisible to a non-Arabic reviewer.
Every fix was applied, not merely logged. Verified live: new pages render 200 in en + ar, zero
mangled Arabic. Platform now **270 catalog items · 3,037 offerings**.
Remaining long tail: 339 concepts named by a single partner — genuinely create-on-demand.

**2026-08-16 WAVE 9 — dead pages made bookable + inventory audit (executed):**
- **31 PUBLISHED partners had pages with nothing bookable** — every one of them carrying
  2,600–6,500 characters of description. Mined with the wave-3 method; all 44 proposed links
  passed verbatim evidence verification (0 dropped). **21 of the 31 now have bookable services**
  (Cairo Catheter Center 4, Prof. Murat Binbay 7, Hassab Labs 2, Golden Care PET…). Platform:
  **3,081 offerings**.
- **The other 10 are a CONTENT problem, not an extraction failure.** Their descriptions are
  condition-education pages ("Possible Symptoms", "Dr X's experience in these cases") plus
  qualifications — they never say which procedures the doctor PERFORMS. Inventing services from a
  specialty would be fabrication. Fix upstream: doctor profiles need a "Procedures performed"
  section; the extraction will then pick them up automatically.
- **26 draft partners are technically complete and invisible to visitors** — full description,
  governorate, specialties AND linked services. The three Andalusia hospitals alone carry 38/37/35
  services. Publishing is a commercial decision (signed agreement), so they are surfaced in
  `Macrocare-Publish-Queue.md`, not published. Likely the largest single inventory unlock available.
- **Correction to an earlier claim in this session:** the "no product/branch leaks in search"
  checks were run with a probe that counted a `results` key the API does not return — it printed 0
  for EVERY query, including valid ones, so it verified nothing. Re-run correctly: search matches
  on display name, medications/devices/branches genuinely stay out, and partners/treatments are
  findable. Conclusion held; the evidence had not.

**2026-08-16 WAVE 10 — the homepage grid was empty, and nothing caught it (fixed, 643865f):**
- `topTreatments.js` called `reorderTranslationsDeep(partRes…)` next to the aggregate fetch while
  `partRes` is declared ~60 lines below — a temporal dead zone throwing on EVERY homepage render.
  Production served **0 treatment links on the homepage in all 9 locales**. Self-inflicted, earlier
  the same day, while fixing blank city names in the secondary locales.
- **The failure mode is the real lesson.** The caller catches and degrades to an empty list, so the
  page returned 200 — and the full pipeline (198 tests, build, 27-route smoke) stayed green while
  the front page's main conversion surface rendered nothing. Smoke exists precisely to catch
  "compiles clean, breaks at render", but only asserted no-5xx. It now supports
  `{path, expect, mustMatch}`; `/en` must contain a real treatment link. Rule added to CLAUDE.md.
- Verified live after deploy: 6 treatment links on /en, /ar and /de.
- Shipped alongside: **partner "Also offered" chips.** The ~1,066 links created today carry
  price=null (never invented) and the priced rail filters `price>0`, so a partner's own page showed
  nothing clickable for them — Cairo Catheter Center described TAVI in prose with no service link
  anywhere. New `getPartnerUnpricedServices` (own cache key, website-visible kinds only,
  degrade-on-failure) renders chips in all 9 locales; verified live: 4 chips on cairo-cath, correct
  Arabic collation on /ar. The priced rail, its FAQ/JSON-LD price copy and the treatment→provider
  direction are untouched.

**2026-08-16 WAVE 11 — content gating everywhere + the partner page's missing landmark:**
- **Six routes now assert CONTENT, not status.** After the empty-homepage bug, `/en`,
  `/en/partners`, `/en/treatments`, `/en/destinations`, `/en/specialties` and `/en/advisory` each
  require a real link in the body (`mustMatch`). CI passes with them, so the assertions work
  against live Directus, not just locally. Every index page's list arrives through a
  degrade-on-failure fetch, which is exactly how a page renders 200 with nothing in it.
- **Swept every page type for the same silent-empty failure**: partners 12, destinations 12,
  specialties 26, blog 7, advisory 1, Cairo providers 24, cardiology providers 12, TKR providers 41,
  ar homepage 6. The homepage was the only casualty; `/en/treatments` showing "0 treatment links"
  was my regex looking for detail URLs on a page that correctly lists 14 CATEGORIES.
- **The partner page kept its substance outside `<main>`.** The landmark held only the header
  block; the treatments rail, the new service chips, the patient reviews AND the FAQ all rendered
  after `</main>` — so screen-reader landmark navigation skipped them and any extractor reading
  `<main>` first (the AEO surface) saw a provider with no services, no reviews and no answers.
  Boundary moved after verifying `main-site-container` sets no width/padding/margin (computed on
  production), so it is layout-neutral. Other page types checked: the category page already keeps
  its 19 treatment links inside; the partner page was the outlier.
- Mobile (375px) spot-check of today's new UI: chips wrap correctly, dark mode holds, the WhatsApp
  greeting bubble auto-dismisses rather than covering content.

**2026-08-16 WAVE 12 — AEO surfaces told AI engines a partial truth (fixed, 151ad45 + 1b0df4b):**
- **llms.txt described a patient platform only.** Zero mentions of the healthcare investment & M&A
  vertical, its live deal listings or their URL pattern — so an engine asked "who advises on buying
  a clinic in Egypt" had nothing, and one asked about Macrocare described half the company. Added
  the service, `/advisory`, and the `{locale}/advisory/opportunities/{deal}` pattern, each labelled
  a commercial listing for investors and explicitly NOT medical advice or a treatment price, so a
  deal's asking price can never be folded into a patient cost answer.
- **`areaServed` added to the MedicalBusiness node**, counted from Directus rather than copied from
  marketing: EG 257 published providers · TR 22 · AE 7 · SA 5 · DE 1 — which happens to match the
  five countries the site already claimed (verified, not assumed). The code comment requires a
  recount before any country is added.
- **Verification trap worth remembering:** the org schema is `!isDev`-gated
  (`NODE_ENV !== 'production' || APP_ENVIRONMENT === 'development'`) and `.env` sets
  APP_ENVIRONMENT=development, so a normal local production build emits **no JSON-LD at all**. My
  first check found zero occurrences — shipping on it would have been shipping unseen structured
  data. Re-render with `APP_ENVIRONMENT=production` to verify schema locally. `llms.txt` is gated
  the same way (404 in dev is deliberate, not a bug).

**2026-08-16 WAVE 13 — the price contract, corrected; published data now gated:**
- **Self-caught error: `partners_catalog.price` is USD, and I had stamped 2,100 rows EGP.**
  `BASE_CURRENCY='EGP'` is the DISPLAY base the site converts INTO — the storage contract is USD,
  stated by `usdToBase(price)` in topTreatments/entityTreatments and `priceCurrency:'USD'` in the
  AggregateOffer schema. The data agrees (median $7,000; $20–90k transplants; $25 consultations).
  Nothing broke visibly because no code reads the column — but the field, its default AND its
  operator note were teaching the next person to enter EGP, which publishes ~50x the real price.
  All rows corrected to USD; note now states the contract at the point of entry.
- **Price audit, both directions.** Over-priced: `$150,000 non-surgical-skin-tightening`
  (Memorial Bahçelievler, **published — live to visitors** and the ceiling of that treatment's
  AggregateOffer) and `$100,000 consultation` (draft partner, invisible). Under-priced: a `$60`
  gallbladder removal owned by a partner named "new test" — draft, so the published-partner row
  filter kept it off the site. Neither auto-corrected: only the person who typed a price knows
  whether it is a package, a typo or a currency slip. See `Macrocare-Price-Review.md`.
- **New CI gate: `check-published-data.mjs`.** Nothing in this repo ever inspected published DATA,
  only code — which is why a "new test" partner with a $60 surgery price survived every review.
  The gate reads the PUBLIC API (no token; a draft named test is fine, a published one is not) and
  fails the build on test-named published rows. It skips on network failure by design. Its first
  pattern flagged `radiology-test` and `cardiac-stress-test` — real procedures — and was
  narrowed to prefix-anchored; a hygiene gate that cries wolf gets muted. Live in CI, green.
- Archived: `test-catalog-1`, `test-catalog-2`, `new-test` (drafts; archived, never deleted).
- **`Macrocare-Content-Queue.md`**: 99 published items have live providers but under 500 unique
  characters, so the thin-content gate holds them out of the sitemap. Ranked by provider count —
  Consultation (98 providers, 12 chars), Intensive care (36), Lab testing (35), X-Ray (19).
  Copy is the only blocker; the gate re-admits each page automatically once written.

**2026-08-16 WAVE 14 — the app's real coupling, verified against today's changes:**
Today's ontology work moved items between categories and ARCHIVED two of them, so the mobile app
needed checking, not assuming. Cloned `MCmobileAPPs@a4b48c7` and resolved every UUID it hardcodes:
- **One genuine coupling: `KEmergencyId` → the `emergency` CATEGORY**, used as
  `filter[category][_eq]` for the app's emergency screen. **Verified intact** — 6 published items
  (heart-attack, intensive-care, burns, intoxication, accidents, general). Today's archiving hit
  `homecare-services` and `home-services`, neither of which the app references.
- The app reads **category, never kind** — which is why re-kinding 22 items was safe for it, and
  why moving an item OUT of the emergency category would NOT be. Recorded in CLAUDE.md.
- **`catalog_kinds.is_app_visible` is read by no client.** The new medication/device/emergency
  kinds marked app-visible will NOT appear in the app without app work; the flag states intent,
  not behaviour. Worth knowing before anyone plans a product launch around it.
- (Two other hardcoded UUIDs are a Directus files folder and a OneSignal push id — not content
  rows, no coupling.)

**2026-08-16/17 WAVE 15 — the location ladder, and Directus stops saying "Treatments":**
The goal restated the target: *not only Egypt, not only Treatments*, with an iPhone-style ladder
(category → item → item in a place → transaction type). Rungs 1–2 already existed; rung 3 only
reached CITY level. Now:
- **`districts.slug` created and backfilled** (54 districts) and granted on BOTH read policies —
  the grant used an explicit field list, so a new field is invisible until added (the documented
  per-field trap, hit again). 288 of 295 published root partners carry a district.
- **`/[locale]/areas/[district]` and `/[locale]/areas/[district]/[item]` shipped** (0f90264):
  "Healthcare in Nasr City" (21 providers), "Spinal Fusion Surgery in New Cairo" (15 providers).
  **+2,728 sitemap URLs → 12,636**, and the pre-existing 1,448 destination combos were verified
  byte-identical BEFORE shipping, because a silent regression there is the one unacceptable
  outcome. Arabic renders RTL; untranslated locales noindex+canonical to /en; zero-provider pairs
  render but noindex.
- **`generateStaticParams` deliberately omitted**, against the brief, on measurement: 1,386 paths,
  ~1,300 Directus round-trips, ~5 min per build, and ZERO html emitted — nothing under `[locale]`
  is prerenderable here (next-intl without `setRequestLocale` + a currency cookie). The bounded
  set is enforced where it has teeth: only provider-backed pairs enter the sitemap.
- **Directus naming corrected to the ontology** (29 labels): `catalog` was still labelled
  **"Treatments"** while holding medications, devices, equipment, properties and emergencies — now
  "Catalog Items (All Kinds)"; `partners_catalog` → "Offerings (Provider × Item)"; `partners` →
  "Providers & Branches"; 20 collections that showed operators raw table names now read plain
  English. "Inbox" restored per the naming freeze (a lead is one KIND of inbox item).
- **AEO: 132 currency codes were a sixth of every priced page's text** (they sit inside `<main>`).
  Seeded to the 9 currencies of served markets, full list on first interaction. Verified live:
  3,763 → 3,220 chars, providers unaffected. Seeded rather than current-only because expansion
  needs hydration — tested, and a tap in the first second would have shown ONE currency.
- **Build-time sitemap trap documented**: `/sitemap.xml` is a static metadata route that returns []
  unless `APP_ENVIRONMENT=production` is set AT BUILD TIME. A build without it ships an empty
  sitemap — ~12.6k URLs invisible to Google, nothing erroring. It cost two false regression
  readings before I understood it.
- Next: home-delivery surface (`/at-home/[city]/[item]` — "Lab tests at home in Cairo", 12
  providers), the rung that matches the goal's "Blood test at Home in Nasr City" example.

**2026-08-17 WAVE 16 — delivery mode gets URLs (live, be400b5):**
`/[locale]/at-home/[city]` and `/[locale]/at-home/[city]/[item]` — the rung the goal named
("Blood test at Home in Nasr City"). Live: "Healthcare at Home in Cairo" (6 services, 20
providers), "Lab testing at Home in Cairo" (12 providers), Arabic RTL, empty cities noindex,
an item not offered at home 404s on the mode gate. **+351 URLs → 12,987**; the 6,516 destination
and 2,728 areas URLs recomputed independently and unchanged.
Only `home` ships: `facility` is the default assumption, `online` maps to app-only kinds.
- **Price honesty, twice.** A hub now claims "starting from" only when ≥3 offerings are priced:
  exactly **1 of 72** home offerings carries a price (a $20,000 home-nursing row, manually
  entered, no unit) and it would otherwise have been the headline price for a whole city and its
  Service-schema `lowPrice`. One number is an anecdote, not a range. Item pages still show that
  provider's own price — a per-provider fact, not an aggregate claim. Recorded in
  `Macrocare-Price-Review.md` with both possible fixes (state the unit, or convert from EGP).
- **Copy quality:** when the item name already carries the mode, the mode phrase is dropped —
  "Home nursing in Cairo", not "Home nursing at Home in Cairo". Detected from the SLUG (English,
  stable) rather than the translated name, so Arabic is fixed by the same rule
  (التمريض المنزلي في القاهرة, without a repeated في المنزل).
- **Self-inflicted, worth recording:** I edited JSX with a Python string-replace — the thing
  CLAUDE.md forbids — and the pattern matched in TWO functions, producing a duplicate `const`.
  The naive fix would have left `h1Key` declared in `buildModeCityItemMetadata` and used in
  `ModeCityItemPage`: compiles clean, throws at render. Same shape as the TDZ that emptied the
  homepage. Caught by checking scopes explicitly rather than trusting a green build.
- **Structure is ahead of the commercial data**: 1 of 72 home offerings priced, and 7 of the 8
  home items have placeholder prose (the item pages suppress it rather than printing it under
  the h1). Judge these pages on that basis.

**Wave-2 remaining queue (not blockers):** 243 buried-prose findings in
scratchpad/wave2-extracts.json (per-partner service extraction beyond the 3 seeds);
homecare-services CATEGORY retirement (needs URL/redirect strategy — items now carry
delivery_modes); Immunotherapy slug-case fix (needs redirect); full Studio UX revision beyond
field ordering (groups/presets per kind); medication/device web-visibility decision (currently
app-only by design); structured branch addresses.

**Same-day follow-up (13c10d9):** smoke fixtures now assert EXACT status for
content-backed routes (published deal + published expert must render 200; an
archived fixture row fails loudly instead of silently downgrading the render
gate). `advisory_experts` (+ translations) granted public read on published
rows so every environment renders expert pages; expert slug fetcher now
throws on failure instead of caching [] (sitemap protection). Pagination
non-issue recorded: worst catalog item = 98 offerings total.

## 7. Staged next (unchanged mechanism)

Order per the Final model, with the deprecations gate before any deletion:

1. **Deprecations mechanism** — the CI-checked registry that killed the four
   half-migrations. Prerequisite to every absorption below.
2. **Properties absorption** — property-type catalog rows; real seller partners
   entered by a human (owner names are facts, not something I invent);
   `partners_opportunities` → offerings; frontend `opportunities.js` reads
   offerings; deprecate the old table + `opportunity_catalog`.
3. **Accreditations** (Phase C) — evidence-gated, two-step ship.
4. **Concepts + aliases** (Phase D) — **schema EXECUTED** (2026-08):
   `concept_kinds` (condition · symptom · body_system · technique) + `concepts`
   (aliases json, codes json, reviewed_by → partners, review dates, translations,
   specialties M2M) + `concept_catalog` (relation ∈ treats|diagnoses|screens|
   prevents|palliates, line). Three shape-proof concepts seeded DRAFT with
   patient-language aliases (en + ar incl. Egyptian register): hair-loss,
   breast-cancer, knee-pain — 7 links to existing catalog items. Routing verified:
   "ورم في الثدي" → breast-cancer → treats breast-cancer-surgery ·
   screens mammography (diagnostic) · diagnoses biopsy-analysis (diagnostic).
   All kinds `is_website_visible=false`; nothing renders until the YMYL gate
   (reviewed_by + unexpired review + ≥3 treats links) and a frontend exist.
   Remaining: clinical prose (human reviewer), the Arabic wave, intake matching.
5. **Draft-category items** — 28 items sit in draft categories (mostly the app's
   emergency/home-services verticals). Category changes MOVE URLs, so these
   resolve inside the URL phase, not before.
6. **Orders with buyer/payer/beneficiary**, then bookings reconciliation
   (mobile-release-gated).

## 8. Invariants added by this round

13. A kind must change the **identifier regime** of a thing, not merely its
    buyer (`equipment` test) or its billing (`plan` test).
14. Confidentiality is a **status on the seller**, never a substitution of the
    platform as the party.
15. The platform appears on a deal as **broker**, a role — the platform-partner
    row is reserved for things the platform itself sells (plans).
16. Kind slugs may be renamed **only while row-count is zero and reference-count
    is zero, both verified** — the window `listing→property` used.

---

## 9. Wave 17 — the URL layer catches up with the ontology (2026-08-17)

The reclassification waves fixed what things *are*. This wave found that the fix
never reached the **URLs**, and closed the gap between "we know it's a
diagnostic" and "we serve it as one".

### The finding

`catalog_kinds.route_prefix` has carried the intended segment since the Kind
architecture landed — `diagnostics`, `services`, `devices`, `products`,
`properties`. **Nothing ever read it.** No route segment anywhere in the app is
derived from `route_prefix`; `getWebsiteKinds()` and `getKindByRoute()` are
exported from `catalogKinds.js` and called from exactly one place
(`deliveryModes.js`), never from `src/app/`.

The consequence, measured against live Directus on 2026-08-17:

| kind | published | has a category | rendered at |
|---|---:|---:|---|
| treatment | 188 | 188 | `/treatments/{cat}/diseases/{slug}` ✅ |
| diagnostic | 27 | 27 | `/treatments/{cat}/diseases/{slug}` ❌ |
| service | 8 | 8 | `/treatments/{cat}/diseases/{slug}` ❌ |
| medication | 10 | 10 | not rendered (`is_website_visible=false`) |
| device | 6 | 6 | not rendered (`is_website_visible=false`) |
| property | 6 | 0 | advisory surface only |

**35 published, website-visible items are served under `/treatments/`.** A blood
test lives at `/en/treatments/advanced-diagnostics/diseases/blood-tests` — the
word "treatments" in the URL of a lab test, in the sitemap, in every internal
link, and in the canonical tag.

The comment in `catalogKinds.js` actively asserted the opposite — that flipping
`is_website_visible` in the CMS was "all it takes to light those surfaces up —
no code change, which is the entire point". That was false and load-bearing:
acting on it would have published 10 medicines at treatment URLs. Corrected in
place.

### What shipped

**One builder, eleven call sites.** `src/utils/catalogUrl.js` is now the only
thing that decides a catalog item's URL — `catalogItemPath`,
`catalogItemPathNoLocale`, `catalogCategoryPath`, `routePrefixForKind`. Adopted
in the sitemap, the partner page, TreatmentsSection, TreatmentGrid,
TopTreatments, Home search, both Navbar menus and Slides. Output is
**byte-identical** to before: `CATALOG_ROUTE_PREFIX` deliberately maps only
`treatment → treatments`, everything else falls through to the default.

That is the point. The migration is now a **one-line change** — add
`diagnostic: 'diagnostics'` to the map — instead of an eleven-file edit, and the
next person cannot get half of it.

**A guard that makes the map un-lie-able.** `scripts/check-catalog-routes.mjs`
(in CI) fails the build if a prefix is declared without a route directory under
`src/app/[locale]/`. Listing `diagnostics` today fails with an explicit message,
because the route does not exist yet. Verified in both directions: exit 1 when
broken, exit 0 when correct. 12 unit tests cover the builder, including the
null-instead-of-`/undefined/` contract.

### What is deliberately NOT done yet

Flipping the map still needs, per prefix: a route tree (item + category), the
`kind` field threaded through the list mappers (`entityTreatments.js` maps
`categorySlug` and `slug` but **not** `kind`, which is why adoption was a no-op),
`permanentRedirect` from the old treatment URL when the kind no longer matches —
the mechanism already exists at
`treatments/[treatmentSlug]/diseases/[catalogSlug]/page.jsx:135` for canonical
category slugs — plus sitemap regeneration and smoke fixtures. Sequenced, not
skipped: 35 indexed URLs move, and they only move once, with 301s.

### Two independent gates hide the pharmacy catalogue

El-Ezaby's 19 linked items (10 medication, 6 device) show nothing on its partner
page, for **two** unrelated reasons — flipping one flag fixes neither on its own:

1. `entityTreatments.js:183/196` — the unpriced "also offered" chips filter on
   `catalog_id.kind.is_website_visible`, server-side *and* again per row.
2. `entityTreatments.js:38` — the priced rail rejects on `!(price > 0)` or a
   missing category, and never requests `kind` at all. Kind-independent.

So a pharmacy needs prices *and* a Kind flip *and* a route. Recorded as the
successor wave.

## 10. Invariants added by this round

17. A Kind's `route_prefix` may be declared in `catalogUrl.js` **only when a
    route exists to serve it** — CI-enforced. A prefix without a route turns
    every link and sitemap entry for that Kind into a 404 while the build stays
    green.
18. **Reclassifying an item does not move it.** Kind is data; the URL is code.
    Until the prefix is routed, a re-kinded item keeps its old URL — which is
    correct, because moving it is a 301 event, not a data edit.

## 11. Wave 17b — what post-deploy verification caught (2026-08-17)

Wave 17 shipped and its own checks were green. A six-dimension probe of the live
site afterwards found that **one of its two headline claims was false**, plus two
pre-existing defects nobody had measured. Recorded because the pattern — green
gates, wrong outcome — is the recurring failure mode on this project.

### The payload trim was a complete no-op in production

Claimed: 35% smaller message payload. Actual on the deployed commit: `/en` grew
by 1,281 bytes, and all 14 supposedly-dropped namespaces were still serialised
into every page.

Cause: `src/app/not-found.js` rendered a second `NextIntlClientProvider` with no
`messages` prop. next-intl's server wrapper is literally
`messages: v === undefined ? await getMessages() : v`, and Next ships the **root
not-found boundary inside the RSC payload of every page**, not just 404s. So one
un-propped provider re-inlined all 31 namespaces sitewide and silently cancelled
the trim done in the layout.

Why the original verification missed it: it checked for raw key paths (0 — correct,
because nothing was missing) and total page size (noisy). Neither can detect
"the trim did not apply". The valid test compares the RSC flight payload against
the visible HTML: **a message string in the flight payload but absent from the
rendered text was never rendered, so it is only there because a whole messages
object was serialised.** Strings in both are ordinary page content.

Fixed: `/en` 412,875 → 379,238 bytes; flight payload 202,856 → 169,285 chars;
genuine leaks 11 → 3 (the residual three are single strings, not namespaces).
`check-client-messages.mjs` now fails the build on **any** provider missing the
prop, which is the only durable guard.

### Treatment category pages served zero links to their items

`/en/treatments/advanced-diagnostics` returned 200 with 25 published items in the
category and **not one** `<a href=".../diseases/...">` in the HTML. `DetailsSlider`
wrapped its entire output in `{isMounted && ...}` because Splide needs the DOM, so
the server rendered an empty div. Every category hub was empty to crawlers and to
any JS-less client — a whole page type contributing nothing to internal linking
for the 1,449 treatment URLs beneath it.

Fixed by rendering the same cards as a horizontally scrollable row server-side and
letting Splide take over on hydration: **0 → 25 links, 2,165 → 9,144 chars of text**
(en and ar alike). The same pattern in `AvailableAtSlider` was hiding partner links
on doctor profiles; fixed alongside.

### 7KB of lorem ipsum per locale

`Careers.lorem_ipsum_dolor_sit_amet_consectetur_a` held 7,083 bytes of placeholder
Latin in all nine locale files (~64KB total) and was being serialised into every
page's payload. The careers detail route now calls `notFound()` — there is no jobs
CMS — so nothing referenced it. Removed from all nine, verified one line changed per
file, zero other strings altered, Arabic and Russian characters intact and no
`u0[0-9a-f]{3}` mangling.

## 12. Invariants added by this round

19. **Every `NextIntlClientProvider` must pass `messages`.** One that does not
    re-inlines the entire locale file into every page on the site, because the root
    not-found boundary ships in every payload. CI-enforced.
20. **A carousel gated on a mount flag renders nothing on the server.** Render its
    items server-side and let the carousel enhance them. Verify with
    `curl <url> | grep -c 'href='`, never in a browser — the browser always has JS.
21. **Measuring "did the payload shrink" by page size or raw-key count proves
    nothing.** Compare flight-payload content against rendered text.
