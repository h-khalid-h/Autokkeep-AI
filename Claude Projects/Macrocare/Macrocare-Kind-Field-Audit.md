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

Opening it needs, in order:
1. A `/medications/{category}/{slug}` route (and `/devices/…`), because
   `check-catalog-routes.mjs` blocks a prefix without a route — correctly.
2. A per-Kind detail template. A medication page is dose/ingredient/prescription, not
   Overview/Symptoms/Diagnosis, and its CTA is *find a pharmacy*, not *request a quote*.
3. Data. All 6 devices have empty `brand` and `model`. The 6 properties have no category
   at all, so they cannot even produce a URL.

The `Drug` and `MedicalDevice` schema types are already wired and waiting.

### 3.3 Kind-level typing cannot separate a test from a scope

`MedicalTest` is right for 22 of the 27 diagnostics. Five are genuinely invasive and would
be better as `DiagnosticProcedure`: `colonoscopy`, `gastrointestinal-endoscopy`,
`biopsy-analysis`, `coronary-angiogram`, `electrophysiology-studies`. Ten imaging items
(`mri-scan`, `ct-scan`, `pet-scan`, `x-ray`, `mammography`, `ultrasound-imaging`,
`bone-density-scan-dexa-`, `echocardiography`, `optical-coherence-tomography-oct`,
`radiology-test`) would be better as `ImagingTest`.

That needs a per-**item** override, not a per-Kind one. The builder already accepts any
type from the allowlist, so the remaining work is one optional Directus field plus
populating ~15 rows. Deliberately not built yet: an empty dropdown on 250 items that
nobody fills is worse than a correct default on all of them.

### 3.4 Flags that are still decorative on the website

`has_inventory`, `has_regulatory`, `has_billing_interval`, `has_provider_listing` and
`price_model` are read by nothing on the site. Today that is harmless — all three
website-visible Kinds are `quote` + `provider_listing`, so there is nothing to vary. They
become load-bearing the moment 3.2 lands, and that is the right time to wire them.

---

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
