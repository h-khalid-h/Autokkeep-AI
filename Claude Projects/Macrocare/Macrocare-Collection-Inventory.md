# Macrocare — Directus collection inventory

**As-is** (measured) and **as-it-should-be** (target). Snapshot taken via the
public API token.

## Method and its limits

`directus_collections` is not readable with the public token, so this was built
by probing 62 candidate names drawn from the codebase, registry patterns and
junction conventions.

**Two limits you must hold in mind reading this:**

1. **`FORBIDDEN` is ambiguous by design.** Directus returns *"You don't have
   permission to access collection X **or it does not exist**"* — one message for
   both cases, so schema isn't leaked. Anything marked FORBIDDEN below is
   **unverified, not absent.**
2. **Counts are live and moving.** During this session `partners_catalog` read
   1,739 then 1,734, and `inbox` 2,066 then 2,075. Treat every number as a
   snapshot.

**Correction to my earlier claim:** I stated `catalog_countries` /
`governorates_countries` were "never created". They return FORBIDDEN, which I
cannot distinguish from "exists but private". The only real evidence is the
comment in `relevance.js` calling the junctions a future phase. **Downgrade that
from fact to inference.**

---

# PART 1 — AS IS

## 1.1 Publicly readable (23 collections)

### Catalog domain

| collection | rows | role |
|---|---|---|
| `catalog` | 168 | items — treatment 149 · app_service 17 · subscription 1 · meta 1 |
| `catalog_kinds` | 7 | registry; `listing`, `product`, `device` empty |
| `categories` | 23 | **mixes 3 axes** — discipline, modality, kind |
| `categories_kinds` | 34 | M2M: which categories a kind permits |
| `specialties` | 55 | hierarchical taxonomy |

### Partner domain

| collection | rows | role |
|---|---|---|
| `partners` | 297 | 295 top-level; `kind` + free-string `type`; **no trust fields** |
| `partner_kinds` | 4 | practitioner · care_provider · channel · platform |
| `partners_specialties` | 2,907 | M2M — ~9.8 specialties per partner |
| `partners_catalog` | 1,734 | **the offering** — partner × item × price |
| `partners_plans` | 4 | Macrocare selling **to** partners ($0–$2,500) |
| `addresses` | **317** | own collection: country + governorate + district + geo Point |

### Place domain

| collection | rows | role |
|---|---|---|
| `countries` | 249 | full ISO list |
| `governorates` | 53 | holds Cairo **and Hamburg, Dubai, Istanbul** |
| `districts` | 55 | third level |

### Content domain

| collection | rows | role |
|---|---|---|
| `blogs` | 241 | posts |
| `blogs_categories` | 9 | **a second category tree** |
| `featured_blog` | 1 | singleton |
| `testimonials` | 7 | |
| `terms_and_conditions` | 1 | singleton |

### SEO

| collection | rows | role |
|---|---|---|
| `seo` | **1,087** | attached per entity |
| `pages_seo` | 15 | static routes |

### Config / lookup

| collection | rows | role |
|---|---|---|
| `languages` | 9 | |
| `medical_tourism_options` | 10 | form options, `type` ∈ travel_preferences 3 · services 3 · accommodation 3 · null 1 |
| `inbox` | 2,075 | leads; `form` free string |

### Translation sidecars (9)

`catalog_translations` 1,491 · `seo_translations` 8,889 ·
`partners_translations` 595 · `countries_translations` 498 ·
`specialties_translations` 488 · `blogs_translations` 483 ·
`governorates_translations` 267 · `categories_translations` 200 ·
`districts_translations` 108

## 1.2 Not publicly readable — existence unverified (15)

`bookings` · `medical_records` · `bookings_medical_records` · `channels` ·
`advisory_experts` · `partners_opportunities` · `reviews` · `accreditations` ·
`faqs` · `careers` · `plans` · `opportunities` · `catalog_countries` ·
`partners_countries` · `governorates_countries`

Some are certainly real — the frontend queries `advisory_experts` and
`partners_opportunities` with a privileged token. Others may not exist at all.

---

## 1.3 The headline finding: translation coverage is a cliff, not a slope

**Measured per locale**, not inferred from an average. (An earlier draft of this
document divided translation rows by entity rows and asserted a distribution from
a mean — unsound. The distributions turned out uniform, so the conclusion held,
but the method did not. These are direct counts.)

| collection | en-US | ar-SA | each of the other 7 | verdict |
|---|---|---|---|---|
| `catalog` | 168 | 168 | **165** | full 9 |
| `specialties` | 55 | 55 | **54** | full 9 |
| `governorates` | 53 | 53 | **23** | **partial — 23 of 53** |
| `partners` | 297 | **298** | **0** | **bilingual** |
| `blogs` | **242** | 241 | **0** | **bilingual** |
| `countries` | 249 | 249 | **0** | **bilingual** |
| `districts` | 54 | 54 | **0** | **bilingual** |

**`blogs` is bilingual.** 241 posts in English and Arabic only, on a site serving
nine locales. Seven locales have a fully-built, newly-crawlable blog section with
nothing in their language — which reframes the pagination fix shipped this week:
it made 236 of 240 posts reachable, in two of nine languages.

`countries` and `districts` at zero means a German visitor reads English place
names inside a German page.

**This is not "some translations are missing".** It is a hard split: catalog-side
content is complete in nine locales; everything partner-, place- and content-side
is bilingual. Any plan that adds locales, or authors concepts in nine languages,
is planning against the wrong baseline.

### Row-count anomalies the per-locale counts exposed

| finding | count | reading |
|---|---|---|
| `partners_translations` ar-SA | **298** vs 297 partners | one orphan or duplicate Arabic row |
| `blogs_translations` en-US | **242** vs 241 posts | one orphan English row |
| `districts_translations` | 54 vs **55** districts | one district with no translation at all |
| `catalog_translations` secondary locales | 165 vs **168** items | 3 items missing all 7 |
| `specialties_translations` secondary | 54 vs **55** | 1 specialty missing all 7 |

The two **excess** rows matter most: an empty translation row is not the same as
an untranslated field, and an empty `ar-SA` row **beats** the `en-US` fallback in
the resolver — it sorts first on `languages_code` match and then renders blank.
These two are the most likely live instances of that class of bug and should be
inspected directly.

## 1.4 Defects visible in the inventory itself

1. **Two category trees.** `categories` (23) and `blogs_categories` (9) — the same
   axis modelled twice for different entities.
2. **`categories` holds three axes** — 2 exact and 5 near slug collisions with
   `specialties` (`cardiology`, `rehabilitation-therapy` are literally both).
3. **Three place tables** — `countries` / `governorates` / `districts` are one
   tree; `governorates` names a jurisdiction that doesn't apply to Hamburg.
4. **`partners.type` is a free string**, and the rendering contract for its 14
   values lives in one client's JS file.
5. **No trust collection is publicly visible** while 16 accreditation claims
   render on the site.
6. **`medical_tourism_options` is an un-named registry** — 10 rows, a `type`
   discriminator, no kind registry behind it. One row has `type: null`.
7. **Two singletons** (`featured_blog`, `terms_and_conditions`) are Directus
   singletons in all but declaration.
8. **`addresses` (317) exceeds `partners` (297)** — 20 orphan or multi-address
   rows worth auditing.

---

# PART 2 — AS IT SHOULD BE

Disposition for every collection above. **Keep · Rename · Absorb · Create ·
Retire.**

## 2.1 Catalog domain

| now | target | action |
|---|---|---|
| `catalog` | `catalog` | **keep** — add `audience`, `codes`, `specialties` M2M |
| `catalog_kinds` | `catalog_kinds` | **keep** — add `diagnostic`, `service`, `drug`; `app_service`→`digital_service`; retire `meta` |
| `categories` | `categories` | **shrink** to merchandising only; discipline values move to `specialties`; `advanced-diagnostics`-type values dissolve into kinds |
| `categories_kinds` | `categories_kinds` | **keep** — this is the reclassification instrument |
| `blogs_categories` | — | **absorb** into `categories` |
| `specialties` | `specialties` | **keep** — becomes the single discipline vocabulary for catalog, partners and concepts |
| — | `concepts` + `concept_kinds` + `concept_catalog` | **create** |

## 2.2 Partner domain

| now | target | action |
|---|---|---|
| `partners` | `partners` | **keep** — absorb `advisory_experts` (kind `advisor`) and `channels` (kind `channel`) |
| `partner_kinds` | `partner_kinds` | **keep** all four |
| `partners.type` | `partner_capabilities` + M2M | **replace** — registry carries `is_person`, `layout`, `schema_type`; `partnerTypeRegistry.js` deleted |
| `partners_specialties` | `partners_specialties` | **keep** |
| `partners_catalog` | **`offerings`** | **rename + absorb** `partners_opportunities` and `partners_plans` |
| `addresses` | `addresses` | **keep** — audit the 20-row excess |
| — | `partner_affiliations` | **create** — practitioner × facility; `parent` can't express it |
| — | `accreditations` + `accreditation_bodies` | **create** — closes the live claims exposure |

## 2.3 Place domain

| now | target | action |
|---|---|---|
| `countries` + `governorates` + `districts` | **`places`** + `place_levels` | **merge** into one tree, 357 rows, `slug` unique per parent |
| — | `catalog_places` / `concept_places` | **create** — `priority_score` + `source`; deletes the hardcoded map in `relevance.js` |

## 2.4 Content domain

| now | target | action |
|---|---|---|
| `blogs` | **`content`** + `content_kinds` | **rename + kind** |
| `featured_blog` | — | **retire** — a flag on `content`, not a collection |
| `terms_and_conditions` | `content` kind `page` | **absorb** |
| `testimonials` | `testimonials` | **keep, separate** — a named person + named procedure is health data with consent and expiry, not a content block |

## 2.5 Commerce and ops

| now | target | action |
|---|---|---|
| `inbox` | `inbox` + `inbox_kinds` | **keep** — `form` replaced by `kind`, registry carries routing |
| `bookings` | `orders` kind `book` | **absorb** — gated on a mobile release |
| — | `orders` + `order_lines` + `order_kinds` | **create** — `order_lines` freezes price and FX |
| — | `people` + `people_kinds` | **create** — identity; verified linking only |
| `medical_records` | `medical_records` | **keep, never absorbed** — different regime |

## 2.6 Config

| now | target | action |
|---|---|---|
| `seo` + `pages_seo` | `seo` | **merge** — one polymorphic attachment |
| `medical_tourism_options` | `option_sets` + `option_kinds` | **rename + formalise** — an unnamed registry today |
| `languages` | `languages` | **keep** |
| — | `fx` | **create** — rate with `valid_from/to`; `order_lines` stamps from it |
| — | `deprecations` | **create** — the deletion mechanism; build **before** phase A |

## 2.7 Net effect

```
today   23 readable + ~15 unverified   ≈ 38 collections + 9 translation sidecars
target  ~30 collections
        7 absorbed · 2 retired · 3 merged into one · 11 created
```

The count barely moves. **The change is not fewer collections — it is that every
remaining one has exactly one job**, and every discriminator lives in a registry
rather than in a free string or a client's source file.

---

## 2.8 What this inventory changes in the plan

1. **The translation baseline was wrong.** I planned around "partners are 2 of 9".
   It is partners, blogs, districts and countries — and the catalog side is
   already complete. Concept authoring should target **Arabic and English only**,
   which is what the entity data actually supports.
2. **The blog is a 2-locale asset on a 9-locale site.** Either 7 locales get
   content or they should not advertise a blog section. This is a decision, not a
   backlog item.
3. **`addresses` is the real place-attachment point**, not `partners` — the merge
   to `places` must go through it.
4. **`medical_tourism_options` is an eighth registry** nobody named, and it
   already has the `type` discriminator pattern. It belongs in the same
   normalisation pass.
5. **The country junctions are unverified, not absent.** Confirm with an admin
   token before planning to create them — they may only need permissions.
