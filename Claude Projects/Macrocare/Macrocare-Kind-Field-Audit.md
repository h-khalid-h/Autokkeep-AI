# Per-Kind fields, UX and schema — full audit

**Question asked:** the catalog item fields are not properly handled per Kind — the same
fields and UX apply to every Kind, which makes no sense when a Treatment, a Medicine, a
Device and a Property are different things. Analyse across Directus, the website and the
app; optimise for SEO, AEO, UX and schema.org.

**Answer, in one line:** the *fields* were already per-Kind in Directus and the operator
form already hides the irrelevant ones — what was completely Kind-blind was everything
*downstream*: the public pages, the structured data, the sitemap surface, and the mobile
app.

Audited 2026-08-17 against live Directus and live production.

---

## 1. What actually exists today

### `catalog_kinds` — the registry (12 rows, all published)

| kind | web | app | route_prefix | clinical | min_days | inventory | regulatory | billing | price_model |
|---|---|---|---|---|---|---|---|---|---|
| treatment | ✅ | ✅ | treatments | ✅ | ✅ | | | | quote |
| diagnostic | ✅ | ✅ | diagnostics | ✅ | | | | | quote |
| service | ✅ | ✅ | services¹ | | | | | | quote |
| medication | | ✅ | — | | | ✅ | ✅ | | fixed |
| device | | ✅ | devices | | | ✅ | ✅ | | fixed |
| product | | | products | | | ✅ | | | fixed |
| equipment | | | — | | | ✅ | ✅ | | quote |
| app_service | | ✅ | — | | | | | | fixed |
| subscription | | ✅ | — | | | | | ✅ | subscription |
| property | | | properties | | | | | | quote |
| emergency | | ✅ | — | | | | | | quote |
| meta | | | — | | | | | | none |

¹ `service` declares `route_prefix=services` but no `/services` route exists, so
`catalogUrl.js` deliberately keeps sending services to `/treatments/…`. Emitting
`/services/` before the route exists would publish links to 404s — `catalogUrl.test.js`
asserts this on purpose.

### `catalog` — 31 fields, and they ARE already per-Kind

Kind-specific columns already exist and the Directus form already hides them by
condition (field groups 1204 Inventory / 1205 Regulatory / 1206 Billing):

- medication: `active_ingredient`, `dosage_form`, `strength`, `prescription_required`, `gtin`
- device: `brand`, `model`, `udi`, `warranty_months`, `regulatory_class`, `sku`
- subscription: `billing_interval`, `billing_interval_count`, `trial_days`
- treatment: `min_days`
- any: `delivery_modes`

So the CMS side of "different Kinds, different fields" was already built.

### Row counts per Kind (published / other)

| kind | published | draft |
|---|---|---|
| treatment | 188 | 10 |
| diagnostic | 27 | 2 |
| medication | 10 | 0 |
| service | 8 | 1 |
| device | 6 | 0 |
| property | 6 | 0 |
| app_service | 5 | 0 |
| emergency | 5 | 0 |
| subscription | 1 | 0 |
| meta | 1 | 0 |
| product / equipment | 0 | 0 |

---

## 2. What was broken — and is now fixed

Everything in this section was verified against live production before the change and
against a built server after it.

### 2.1 Clinical tabs on non-clinical items — FIXED

Every catalog item rendered **Overview / Symptoms / Diagnosis**, regardless of Kind.
`has_clinical_content` is false for `service` and nothing read it.

Live consequence: `yoga-retreats` published a **Symptoms** heading over copy beginning
*"Yoga retreats are not associated with specific medical symptoms"* — an author writing
around a label they could not change.

The fix does **not** hide the copy. Three published services hold real prose in those
fields precisely because they were the only rich-text boxes on offer:

| item | chars that would have been deleted |
|---|---|
| air-ambulance-and-medevac | 3,581 |
| site-clinic | 2,618 |
| yoga-retreats | 1,786 |

For a non-clinical Kind that prose is **merged into Overview**. Nothing is lost, the wrong
labels are gone, and no new locale strings were needed across 9 files.

Measured, built server vs live production:

| page | before | after | tabs |
|---|---|---|---|
| yoga-retreats | 7,412 | 7,350 | 3 → 1 |
| air-ambulance-and-medevac | 14,365 | 14,303 | 3 → 1 |
| site-clinic | 11,699 | 11,637 | 3 → 1 |
| orthodontics-braces (treatment) | 8,214 | 8,200 | unchanged |
| blood-tests (diagnostic) | 9,194 | 9,180 | unchanged |

The 62-character delta is the two tab labels.

The `MedicalDisclaimer` is deliberately **not** gated on this flag. An air ambulance and
an on-site clinic are medical services whether or not "Symptoms" is a sensible heading.

### 2.2 Every item published as `MedicalProcedure` — FIXED

The single largest structured-data defect. `generateMedicalProcedureSchema` hardcoded the
type, so a blood test, an MRI, a yoga retreat, an air ambulance and an on-site clinic were
all published to Google and to answer engines as **medical procedures**.

`src/utils/catalogSchemaType.js` now maps Kind → schema.org type:

| kind | @type | why |
|---|---|---|
| treatment | `MedicalProcedure` | unchanged |
| diagnostic | `MedicalTest` | a test is not a procedure |
| service | `Service` | no medical entity node at all |
| medication | `Drug` | ready for when the Kind gets a route |
| device | `MedicalDevice` | " |
| product / equipment / property | `Product` | " |
| app_service / subscription / emergency | `Service` | " |
| meta | *(none)* | groups other rows; describes nothing actionable |

Two structural rules fall out of this and are enforced in code:

1. schema.org defines `offers` on **neither** `MedicalProcedure` **nor** `MedicalTest`.
   So a priced clinical item keeps a **separate** `Service` node carrying the
   `AggregateOffer`. A `Service`-typed Kind gets **one** node, not two — the commercial
   node *is* its entity node.
2. `status` is defined on `MedicalProcedure` and its subtypes only. It is no longer
   emitted on `MedicalTest`, `Drug` or `MedicalDevice`, where it is an undefined property.

Verified on the rendered JSON-LD of all four page types that build a graph:

| page | @graph types |
|---|---|
| treatment item | BreadcrumbList, **MedicalProcedure**, Service, FAQPage |
| diagnostic item | BreadcrumbList, **MedicalTest**, FAQPage |
| service item (yoga) | BreadcrumbList, **Service**, FAQPage |
| service item (air ambulance) | BreadcrumbList, **Service**, FAQPage |
| treatment × city | BreadcrumbList, **MedicalProcedure**, Service, FAQPage |
| diagnostic × city | BreadcrumbList, **MedicalTest**, FAQPage |
| at-home × city × item | BreadcrumbList, **MedicalTest**, FAQPage |
| district × item | BreadcrumbList, **MedicalProcedure**, Service, FAQPage |

No page publishes two entities for one thing, and no page publishes a type its Kind is not.

Three of the four call sites did not fetch `kind` at all. That is now selected, and the
two affected `unstable_cache` keys were bumped (`treatment-in-destination-v3`,
`district-item-v2`) — a stale entry has no `kind` field and would have kept typing every
item as the default for the rest of a 6-hour window.

`scripts/check-catalog-kinds.mjs` (in CI) fails the build if Directus grows a Kind with no
type declared, and rejects a type outside the known schema.org vocabulary. Without it a
new Kind would fall back to `MedicalProcedure` silently — which is the exact bug the map
exists to prevent.

### 2.3 "Min 1 day" on things you do not stay for — FIXED

`has_min_days` is true for `treatment` only, but three non-treatment rows carry
`min_days = 1` left over from when the field applied to everything:
`genetic-testing`, `coronary-angiogram`, `air-ambulance-and-medevac`.

Production today renders **"Min 1 day"** on the genetic-testing page and on the air
ambulance page, and feeds the same figure into the generated FAQ as an answer about
length of stay for a medevac flight. Now gated on the flag.

### 2.4 Non-website Kinds served as bookable procedures — FIXED EARLIER THIS WAVE

`Concor 5mg (Bisoprolol)` and `Standard Wheelchair` were reachable at treatment URLs in
all 9 locales, typed `MedicalProcedure`, with a "Book now" CTA. The item query now carries
`filter[kind][is_website_visible][_eq]=true` and they 404.

---

## 3. Still open — with the reason, not just the label

### 3.1 The mobile app is completely Kind-blind

`MCmobileAPPs/lib` contains **zero** references to `kind`, `catalog_kinds`, or any
Kind-specific column (`active_ingredient`, `dosage_form`, `prescription_required`,
`billing_interval`, `delivery_modes`). It reads `catalog` in exactly one place —
`emergencyTypesService.dart`, filtered by the hardcoded emergency **category** UUID
`02ed58f9-3631-4498-aaae-2d49b4a6f0af`.

Consequence: `is_app_visible` is decorative. It is true for medication, device,
app_service, subscription and emergency, and turning it on changes nothing in the app.
16 published rows (10 medications, 6 devices) are marked app-visible and are invisible.

This needs app work, not backend work. Until it is done, treat `is_app_visible` as a
statement of intent.

### 3.2 Medication and device have no website surface

10 medications and 6 devices are published and cannot be reached from the web at all.
This is the concrete "not only Treatments" gap: El-Ezaby Pharmacies is a partner with
medications that have nowhere to appear.

**The blocker is content, not code.** Measured 2026-08-17 across every published row:

| kind | rows | with a description | categories | partners linked |
|---|---|---|---|---|
| medication | 10 | **0** | ✅ all 10 | 2 each |
| device | 6 | **0** | ✅ all 6 | 1–2 each |
| property | 6 | **0** | ❌ none | 0–3 |

Not one of the 22 rows has a single character of description in any language. Publishing
them today would create 22 pages with zero unique content — precisely what the
`MIN_UNIQUE_CHARS = 500` thin-content gate exists to stop, so they would be excluded from
the sitemap anyway, and any that rendered would be doorway pages.

I will not write the missing copy. Descriptions of specific named medicines
(`concor-5`, `augmentin-1g`, `glucophage-1000`…) are YMYL drug information; inventing it
would be both a fabrication and a real safety risk. It needs a pharmacist's text, or a
licensed source Macrocare can attribute.

So the order is:
1. **Content for 16 rows** (10 medications, 6 devices) — the only genuinely blocking item,
   and the only one that needs a human.
2. A `/medications/{category}/{slug}` route (and `/devices/…`), because
   `check-catalog-routes.mjs` blocks a prefix without a route — correctly.
3. A per-Kind detail template. A medication page is dose/ingredient/prescription, not
   Overview/Symptoms/Diagnosis, and its CTA is *find a pharmacy*, not *request a quote*.
4. Properties additionally need a category each; without one they cannot form a URL at all.

Devices also have empty `brand` and `model` on all 6 rows. The `Drug` and `MedicalDevice`
schema types are already wired and waiting.

### 3.3 Per-item schema type — considered and DECLINED

Kind-level typing cannot distinguish a blood test from a colonoscopy. Five of the 27
diagnostics are genuinely invasive and could be `DiagnosticProcedure`
(`colonoscopy`, `gastrointestinal-endoscopy`, `biopsy-analysis`, `coronary-angiogram`,
`electrophysiology-studies`); ten imaging items could be `ImagingTest`.

I built the code path for it (`generateCatalogEntitySchema` accepts any type in the
allowlist) and then decided **not** to add the Directus field. The reasoning:

- schema.org defines `MedicalTest` as "any medical test, typically performed for
  diagnostic purposes". A colonoscopy IS one. `MedicalTest` is not *wrong* for any of the
  27 — it is merely less specific for 15.
- `ImagingTest` and `MedicalTest` are both MedicalTest types; a consumer reading either
  understands the same thing. The refinement changes precision, not meaning.
- Against that, a per-item dropdown asks a content operator to choose between
  `MedicalTest`, `ImagingTest` and `DiagnosticProcedure` on every new row — the exact
  operator burden the Kind-level map exists to avoid, for a distinction with no
  downstream consequence.

Revisit only if an answer engine is observed distinguishing them, or if a Kind arrives
whose items genuinely span two schema.org branches. `GET /fields/catalog/schema_type`
returns 403 (absent) as of 2026-08-18.

### 3.4 Flags that are still decorative on the website

`has_inventory`, `has_regulatory`, `has_billing_interval`, `has_provider_listing` and
`price_model` are read by nothing on the site. Today that is harmless — all three
website-visible Kinds are `quote` + `provider_listing`, so there is nothing to vary. They
become load-bearing the moment 3.2 lands, and that is the right time to wire them.

---

### 3.5 Three visitor-facing strings said "treatment" on non-treatments — FIXED

Live on production before this wave, on a blood-test page and a yoga-retreat page:
`"Treatment prices only — travel and stay are estimated separately…"`, the button
`"Explore all treatments"` (which links to *that item's* category), and
`"Compare related procedures…"` — the last phrase also appearing inside
`faqAlternativesA`, which is published as FAQPage JSON-LD and therefore read by answer
engines.

As with the Symptoms heading, the copy had already started apologising for the label: the
blood-test text reads *"'Treatment' is not the blood test procedure itself, but rather the
treatment plan"*, and the yoga text *"The 'treatment' in a yoga retreat is the entire
retreat experience"*. Three separate authors writing around labels they could not change
is the clearest possible signal that the labels were wrong.

Now Kind-neutral in all 9 locales, as minimal clause swaps so the rest of each vetted
sentence is byte-identical. The CTA reuses `Navbar.view_all`, already translated
everywhere, rather than inventing a tenth string.

**A second pass found three more**, caught by auditing the rendered live page rather than
by grepping for the word:

| key | was | why it matters |
|---|---|---|
| `Common.treatment_price_only` | "Treatment price only" | the price badge on EVERY item page — all 8 services and 27 diagnostics |
| `Common.ai_summary_treatment` | "Treatment prices start from … covering the treatment itself" | the AI-summary block, written specifically for answer engines |
| `Common.ai_summary_city_treatment` | same, on treatment × city | same, across 6,507 programmatic pages |

The two AI summaries are the highest-value of the seven: they exist to be quoted by
answer engines, so a wrong noun there propagates into generated answers. The redundant
"covers the treatment itself" clause was dropped rather than reworded — it says nothing
the neighbouring "flights and accommodation are not included" does not, and every neutral
rewording of it collided with a Kind name ("service", "procedure").

Still open, deliberately: `TopTreatments.subtitle` ("Treatment prices from our verified
network…") sits under a homepage section titled *Top Treatments* that now shows mixed
Kinds. Renaming that section is a branding decision, not a bug fix.

### 3.8 The catalog hub was still a disease encyclopedia — FIXED

Auditing the rendered `/en/treatments` turned up something bigger than a noun. Its **h1
was "Explore Diseases and Their Symptoms in Detail"** — on a page that lists categories of
treatments, diagnostics and services, contradicting its own meta description ("a wide
range of medical treatments"), and using precisely the disease-centric framing that
dropping the `/diseases/` URL segment was meant to end.

The subtitle beneath it went further, describing a symptoms-and-causes reference work and
promising "a list of recommended specialist doctors" the page does not provide. The search
box read "Search for the disease".

All three rewritten in 9 locales to describe what the page actually does, and the keys
renamed (`ExploreDiseases` → `exploreCatalogTitle`, `YouCanSearchFor` →
`exploreCatalogSubtitle`, `SearchForTheDisease` → `searchCatalogPlaceholder`) so the next
reader is not misled by a key holding the opposite of its name. The new h1 reuses the
exact Kind plurals now stored in `catalog_kinds`, so the hub, the category headings and
the navigation share one vocabulary.

The general lesson, which cost two passes to learn: **grepping the source finds strings;
rendering the page finds defects.** Both the AI-summary strings in 3.5 and this h1 were
invisible to a source grep for the obvious word, because they live under names that do
not contain it.

Worth noting for the next wave: `catalog_kinds` translations exist in **en-US and ar-SA
only**. Any UI that renders a Kind's own name (the category-page heading already does,
via `plural_name`) shows English on the other 7 locales.

### 3.6 Services still lived at /treatments/ URLs — FIXED

The last place on the site that still said an air ambulance was a treatment was
the URL itself. `service` declared `route_prefix=services` in Directus and no
route existed behind it, so all 8 published services were served at
`/treatments/{category}/{slug}` — in the URL, the canonical tag, the sitemap
entry and every internal link.

`/services/{category}` and `/services/{category}/{slug}` now exist. Old URLs 308
through the same registry-driven guard the diagnostics migration uses, so the
redirect cannot go stale when an item is re-kinded.

**The trap this migration set, and how it was caught.**
`medical-assistance-services` holds six services and *no treatment at all*, so
the instant `/services` existed, `/treatments/medical-assistance-services` — a
live, indexed 200 — had nothing left to list and the existing guard would have
hard-404ed it, throwing the ranking away. `CatalogCategoryPage` now 308s a
category whose children have all moved to exactly one other prefix.

The first version of that redirect applied to *every* prefix, and smoke
immediately failed on `/en/diagnostics/dental-care` and `/en/services/dental-care`
returning 308 where they must 404 — because it had quietly made all 36 categories
resolve under all 3 prefixes in all 9 locales, re-opening the crawlable-nonsense
surface the 404 was written to close. It is now restricted to the DEFAULT prefix,
which is precise: every item lived under `/treatments` before the Kind routes
existed, so that is the only shape with inbound links to preserve.

Three link builders and the sitemap also pointed at the old URL:

| surface | fix |
|---|---|
| sitemap | category hubs derived from the ITEMS in a category, never from its Kind tags — a sitemap must list destinations, not redirects |
| mega-menu | category header link via the new `categoryHomePath` |
| /treatments index card | same, with `catalog.kind` added to the query (cache key → v2) |
| homepage search hit | same, with `catalog.kind` added to `/api/search` |

`categoryHomePath` prefers the default prefix whenever a category still hosts
anything routing there, so `wellness-and-preventive-care` (10 treatments + 1
service) keeps its indexed `/treatments` URL rather than moving for the sake of
one item.

### 3.7 Kind names were English on 7 of 9 locales — FIXED

`catalog_kinds` had translations for `en-US` and `ar-SA` only, so the Kind
heading on every category page read "Diagnostics" or "Treatments" in English on
the German, French, Spanish, Italian, Polish, Russian and Turkish pages. 21 rows
added (3 website-visible Kinds x 7 locales); the `treatment` plurals were taken
verbatim from the site's own vetted `Navbar.treatments` string so the heading and
the navigation cannot drift apart.

Verified live in all 9 locales, and it reached production **in seconds without a
deploy** — `catalog_kinds_translations` is one of the 21 collections the
revalidate Flow watches.

### 3.9 Country-aware headings are country-INVARIANT in the server HTML — observation only

While sweeping every hub page's `h1`, `/en/faq` reads **"Frequently Asked Questions in
Egypt"** — and it still reads Egypt with `macrocare_country` set to TR, SA or AE.

That is not a bug in the FAQ page. `FaqComponent` is a `'use client'` component that reads
`useCountry()` from React context, so the server renders the context default and the real
country appears only after hydration. The consequences are worth knowing:

- Every crawler, and every visitor's first paint, sees "in Egypt" whatever their country.
  Googlebot carries no country cookie, so the country-aware heading earns no SEO benefit
  in any market — it only produces a hydration swap for real visitors.
- The FAQ answers themselves are generic (what services, how to book, medical records).
  Scoping the whole page to one country in the h1 is questionable regardless of which
  country it names, and cuts against "not only Egypt".

Deliberately NOT changed here. Making country-aware copy correct in the server HTML is an
architecture change to the whole country subsystem, and whether the FAQ should name a
country at all is a product decision. Flagged for a decision, with the measurement above.

### 3.10 Medications reached nobody — FIXED (the pharmacy surface)

Section 3.2 said medication/device were blocked on CONTENT. That was true for giving them
their own pages, and it is still true. But it hid a nearer problem: the links already
existed and produced nothing.

**What was already there.** All 10 medications linked to BOTH root pharmacies —
`el-ezaby-pharmacies` and `fouda-pharmacies` — 20 `partners_catalog` rows. Plus 10 device
links. Every one unpriced.

**What a visitor saw.** `/en/partners/el-ezaby-pharmacies` named **zero** of its ten
medications. So did Fouda. And all ~470 branch rows were dead ends: `noindex`, ~1,900
characters, and not one link out — so even the brand page was unreachable from a branch.

**The fix that was NOT applied.** Flipping `catalog_kinds.medication.is_website_visible`
is the obvious move and would have reverted `00759fc` from the same day: that Kind has no
`route_prefix`, so its items fall back to `/treatments/{category}/{slug}` and are
published as `MedicalProcedure` — the exact bug where a wheelchair and a beta blocker were
served as bookable medical procedures in 9 locales.

**What was applied.** The goods surface on the PROVIDER page as plain-text chips with no
`href`. That is not a workaround for the missing route: it is the rule the existing chip
fetcher already states — *"chipping one would link a visitor to a 404"* — respected rather
than overridden.

**The gate is `has_inventory`, and the measurement is the whole argument.** Across every
published link whose Kind is not website-visible:

| kind | links | has_inventory | on what |
|---|---|---|---|
| app_service | 101 | ✗ | 75 doctors, 18 hospitals |
| emergency | 48 | ✗ | hospitals, doctors |
| **medication** | **20** | **✓** | **pharmacies only** |
| **device** | **10** | **✓** | **pharmacies only** |
| property | 5 | ✗ | a tourism agency |
| meta | 1 | ✗ | a hospital |

185 rows; only 30 are stocked goods. Dropping the visibility filter naively would have put
**Chat and Call — the Macrocare App's own products — on 75 doctors and 18 hospitals**,
telling visitors a hospital sells them the app. `has_inventory` is true for exactly
medication/device/product/equipment. Section 3.4 of this file called that flag decorative;
it now has a job.

**Verified live:** El Ezaby 16 chips, Fouda 14 (Fouda links 4 devices where El Ezaby links
6 — real data, not a bug), both locales, no chip is an anchor, hospital pages unaffected.
Two of the 16 are `standard-wheelchair` and `concor-5` — the items `00759fc` had to 404.

**Branch → brand.** Branch pages now carry "Part of {brand}", linking to the published
parent only. The reverse direction is deliberately NOT linked, and that asymmetry is
correct: brand→branch would advertise 462 noindex pages to crawlers, while branch→brand
gives a visitor already there a route to the real content and passes `follow` signal up to
an indexable page. `HospitalContent.jsx` states the first half of that rule in its own
comment; this completes it.

The query change was the risk, not the UI: `parent.translations` on the partner fetch would,
if not publicly readable, reject the ENTIRE partner query under the per-field permission
rule — every partner page on the site. Verified unauthenticated before any render code, and
the cache key went v4 → v5 because a v4 entry holds `parent` as a bare id.

**Search.** Typing "Panadol", "Augmentin" or "wheelchair" returned ZERO hits in every
group — the items were on a page and reachable only by someone who already knew to go
there. `/api/search` now also matches a provider by what it STOCKS, folded into the
existing providers group: the pharmacy is the answer to "where do I get Panadol", and its
page names the item. Queried from the LINK side, because two independent filters across an
M2M can be satisfied by two different links — one supplying `has_inventory`, another the
name match — returning a provider that stocks nothing matching.

Live: Panadol → both pharmacies; wheelchair → El Ezaby only (its sole stockist); "El
Ezaby" → the pharmacy name-first; cairo and cardiology unchanged.

*A performance note worth keeping.* That query measured **45s** from a dev machine, which
would normally end the idea. An EXISTING search query measured 45.3s beside it while the
live endpoint answered in 1.1s — identical timings being the dead-Cloudflare-edge
signature, not query cost. Pinned to the healthy edge: 0.30s, against 0.37s and 0.29s for
the queries it joins. Always re-measure against `188.114.97.6` before believing a slow
number from this network.

**The 472 branch links: declined, and NOT merely on principle.** Every consumer of
`partners_catalog` was checked. Each one either gates on Kind (`is_website_visible` /
`has_inventory`, which excludes a branch's medications) or filters to root partners
(`parent][_null]=true`, which excludes branches outright) — the district, delivery-mode,
destination, sitemap, search and partner-page fetchers all do one or both. So 10 items ×
472 branches = **4,720 rows that would surface in exactly zero places**, while asserting
what each specific branch stocks. That is not a cautious refusal; adding them is pure
downside.

The branch→brand link solves the same discovery problem honestly: the chain-level fact
("El Ezaby carries Panadol") is true and already recorded, and the visitor gets one click
to the page that states it.

**Still genuinely open:** all 20 links are unpriced on a Kind whose `price_model` is
`fixed`. That one needs a pharmacy's price list. Inventing it is the same fabrication the
price review refused 34 times.

## 4. Files

| file | role |
|---|---|
| `src/utils/catalogSchemaType.js` | Kind → schema.org type; medical-entity and `status` predicates; `kindSlugOf` reads both Directus shapes |
| `utils/Seo.js` | `generateCatalogEntitySchema` (was `generateMedicalProcedureSchema`); `generateTreatmentOfferSchema` gained `schemaType` / `requirePrice` |
| `src/Components/Catalog/CatalogItemPage.jsx` | clinical-copy merge, min-days gate, per-Kind entity node |
| `src/app/[locale]/destinations/[destinationId]/[catalogSlug]/page.jsx` | + `kind` in fields, cache key → v3 |
| `src/app/[locale]/areas/[districtSlug]/[catalogSlug]/page.jsx` | per-Kind entity node |
| `src/Components/DeliveryMode/ModeCityItemPage.jsx` | per-Kind entity node |
| `src/utils/districts.js` | + `kind.slug`, cache key → v2 |
| `scripts/check-catalog-kinds.mjs` | CI guard |
| `tests/seo-schema.test.js` | 7 new assertions |

### 3.10 The email path — checked, and deliberately NOT changed

The lead emails were the last unexamined surface, and the one place a Kind mislabel would
reach a person directly rather than a page. Both builders are Directus **Run Script**
operations, not mail templates (editing the template does nothing — see CLAUDE.md).

| operation | audience | Kind-blind wording |
|---|---|---|
| `build_ack_email` | **the customer**, localized per language | **none** |
| `build_lead_email` | the Macrocare team (`read_contact_emails[0].emails`) | one label: `Treatments selected` |

So a customer never receives a mislabelled Kind. The single instance is an internal label
that will now read "Treatments selected" for a blood test or an air ambulance, because the
quotation picker offers all three website-visible Kinds.

**Left alone on purpose.** The benefit is one word on an internal email to a team that
already knows what it sells. The cost of being wrong is that a live Run Script delivering
every lead notification stops working — and there is no way to test that change short of
generating a real lead into production. CLAUDE.md records these emails failing silently
once already. A cosmetic label does not justify touching the lead-delivery path.

Worth doing at the same time as the next deliberate change to that Flow, not on its own.

---

## 5. The Macrocare App — the answer is sharper than "it is Kind-blind"

The first pass recorded that `MCmobileAPPs/lib` contains zero references to `kind`,
`catalog_kinds` or any Kind flag, and concluded the app was Kind-blind. True, but it
misses what actually governs the app today.

**The app's Kind exposure is ACCIDENTAL.** It reads no flag. Its browse query
(`categories_query_params.dart`) filters on two incidental conditions — the item must have
a category, and it must have a partner link. Kind never enters. Measured 2026-08-18:

| kind | is_app_visible | has category | has partner | reachable in app? |
|---|---|---|---|---|
| treatment | ✅ | 188/188 | 176/188 | yes |
| diagnostic | ✅ | 27/27 | 26/27 | yes |
| medication | ✅ | 10/10 | 10/10 | yes |
| service | ✅ | 8/8 | 7/8 | yes |
| device | ✅ | 6/6 | 6/6 | yes |
| app_service | ✅ | 5/5 | 2/5 | yes |
| emergency | ✅ | 5/5 | 5/5 | yes |
| **property** | ❌ | **0/6** | 3/6 | no — blocked ONLY by having no category |
| **subscription** | ✅ | 1/1 | **0/1** | no — an app-visible Kind that is invisible |
| **meta** | ❌ | 1/1 | 1/1 | yes — and DELIBERATE, see below |

It *looks* like the app honours `is_app_visible`. It does not — the coincidence is held
up by data accidents. One of the mismatches turned out to be deliberate design and one is
a latent risk:

### The one I called a leak — I was WRONG, it is deliberate

I first read the `meta` row **"Medical Tourism"** (category `general`, linked to
`saudi-german-hospital-hail`, published) as a live leak into the app, and listed three ways
to remove it. Checking the category before touching anything overturned that completely:

- `general` is **`status: draft`** — so it never renders on the website. Confirmed:
  `/en/treatments/general`, `/en/diagnostics/general` and `/en/services/general` all 404.
- It is tagged with exactly **`app_service`, `meta`, `subscription`** — precisely the three
  Kinds that are app-only and have no web surface.
- It holds `second-opinion` (app_service), `macrocare-plus` (subscription),
  `medical-tourism` (meta) and a draft `cbc`.

That is not an accident. It is a purpose-built, deliberately-draft **app-only shelf**, and
"Medical Tourism" appearing in the app is the intent, not a defect. Had I applied any of my
three "fixes" I would have removed a deliberately configured item from the app.

**The correction that matters:** I inferred a defect from a flag mismatch
(`meta.is_app_visible = false` while the row is app-reachable) without first asking whether
the configuration was deliberate. The draft status plus the exact three-Kind tagging is
unmistakable intent. What is actually wrong here is the **flag**, not the data —
`is_app_visible=false` on `meta` contradicts a `general` category deliberately tagged
`meta`. That is a one-field correction in the registry for the owner to confirm, not a
data cleanup.

### The latent ones

- **`property` is one field away from leaking.** All 6 rows are hidden only because none
  has a category — and 3 already carry partner links. Assign a category to a clinic
  listing and it appears in the app as a treatment, with no code change anywhere.
- **`subscription` is app-visible and invisible**, because its single row has no partner
  link. The flag says show it; the data says no.

### What this means for the flag

`is_app_visible` is not merely decorative — it is *contradicted*. Two Kinds behave
opposite to their flag right now. The one-line fix on the app side is a Kind filter in
`categories_query_params.dart` (mirroring the website's
`filter[kind][is_website_visible][_eq]=true`), but that needs an app release, so until
then the flag must be read as intent and the DATA is what actually gates the app.

### Prices in the app

`KCategoriesFields` includes `catalog.partners.price`, so the app does read prices even
though the `treatment*` models have their `price` field commented out. The 99 withdrawn
prices therefore reach the app too — the app will show no price where it previously showed
a wrong one, which is the same improvement as on the web.
