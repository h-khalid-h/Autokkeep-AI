# Macrocare — target state: Kinds, collections, migration

Specification v2. Nothing implemented. Every number was read from live Directus
or production, not assumed.

Rewritten against three explicit criteria — **agnostic** (no domain word baked
into structure), **scalable** (survives 10× geography, locales, kinds and URLs),
**efficient** (cheap to query, cheap to edit, cheap to keep correct).

---

## 1. Decisions

| # | Decision | Why |
|---|---|---|
| **D1** | Kinds drive the URL space, via `url_segment` on the registry | Already the de-facto behaviour: only `treatment` and `listing` are website-visible, and `listing` already lives at `/advisory/opportunities/`. Free now, a migration later. |
| **D2** | `orders` is new; `bookings` is **frozen**, not renamed | The app writes `bookings`; renaming 404s it, and a store release is blocked behind the unshipped security build. Frozen = no new fields, no new writers, so the divergence cannot grow. |
| **D3** | Partners keeps two axes — it already has them | `kind` (practitioner 203 / care_provider 93 / platform 1) and `type` (doctor 203 / hospital 71 / laboratory 6 / …). Promote `type` to a registry, make it multiple. Don't invent vocabulary. |
| **D4** | **`concepts` + `concept_kinds`**, not a `conditions` collection | *Changed from v1.* One collection with kinds (condition, symptom, body_system, technique) scales to the intake's symptom vocabulary without a new collection each time, and mirrors `catalog` exactly. |
| **D5** | Sitemap becomes an **index** with per-kind children | Measured requirement, not hygiene — see §6. |
| **D6** | `governorates` and `partners_catalog` are **not renamed** | §8. Cost exceeds benefit; both get a level/label fix instead. |

---

## 2. Governing principle

Four axes. Collapsing any two is the failure this spec prevents.

> **Kind** — what a row *is*. Registry-backed, single, drives schema + URL.
> **Category** — what it's *about*. Editorial, open, never in a URL.
> **Hierarchy** — what *contains* it. `parent` self-reference.
> **Capability** — what it can *do*. Open, multiple.

**Misuse test:** if a Kind value changes *who may read the row*, *how long it is
retained*, or *whether it carries PHI*, it is not a Kind — it is a different
collection.

**Symmetry rule:** every polymorphic main is `X` + `X_kinds` + optional
`categories_kinds` gating. Learn the pattern once, apply it everywhere it fits,
and refuse it where it doesn't (§5.7).

---

## 3. Verified current state

| collection | rows | discriminator |
|---|---|---|
| `catalog` | 168 published | `kind` → `catalog_kinds` (7) |
| `catalog_kinds` | 7 | treatment\*, listing\*, product, device, subscription, app_service, meta |
| `categories` / `categories_kinds` | 23 / 34 | M2M category ↔ kind |
| `partners` | 297 (295 top-level) | `kind` → `partner_kinds` (4) **+** `type` free string (11 values) |
| `partner_kinds` | 4 | practitioner\*, care_provider\*, channel, platform |
| `partners_catalog` | 1,739 | — (this is the offering) |
| `specialties` | 55 | hierarchical |
| `governorates` | 53 | hierarchical, holds Cairo **and Hamburg, Dubai, Istanbul** |
| `blogs` | 241 | `category` |
| `inbox` | ~2,066 | `form` free string — de-facto kind |
| `bookings` | — | app-written |

\* `is_website_visible: true`

**Translation coverage is uneven and it has already caused an outage-class bug:**
catalog carries 9 locales; **partners carry only en-US and ar-SA — zero rows in
the other seven**, which is what rendered 5-of-7 provider cards blank on `/de`,
`/tr`, `/fr` until this week.

Absent: `concepts`, `concept_kinds`, `concept_catalog`, `partner_capabilities`,
`inbox_kinds`, `orders`, `order_kinds`, `content_kinds`.

---

## 4. Kind registry — one shape, everywhere

`catalog_kinds` and `partner_kinds` already have `slug`, `sort`, `status`,
`is_website_visible`. Everything below is additive.

| field | type | purpose |
|---|---|---|
| `slug` | string | **API contract.** Never renamed. |
| `translations.label` / `.plural` | string | display, 9 locales |
| `icon`, `sort`, `status` | | admin |
| `is_website_visible` | bool | already gates the sitemap — preserve this meaning |
| `url_segment` | string, null | null ⇒ no public URL space |
| `route_template` | string, null | `/{locale}/{segment}/{slug}` |
| `sitemap_group` | string, null | which child sitemap this kind lands in (§6) |
| `allowed_categories` | M2M | the existing `categories_kinds` pattern |
| `required_fields` | json | admin validation hint, per kind |

**Rule:** display text changes go in `translations.label`, never in `slug`. Three
clients pin the slug.

---

## 5. Target state per module

### 5.1 Catalog — refine only

Keep `catalog` + `catalog_kinds`. The schema is already agnostic and already
carries the commerce fields (`sku`, `gtin`, `brand`, `model`, `udi`,
`regulatory_class`, `billing_interval`, `trial_days`, `warranty_months`).

| kind | url_segment | public | sitemap_group |
|---|---|---|---|
| treatment | `treatments` | yes | treatments |
| listing | `advisory/opportunities` | yes | advisory |
| product | `products` | later | products |
| device | `devices` | later | products |
| subscription / app_service / meta | — | no | — |

**`catalog.category` stays single-valued.** Every item has exactly one today;
M2M is a change with no current demand.

**Field-count discipline:** `catalog` is at ~24 columns. A field earns a real
column if it is filtered, sorted, or used by ≥2 kinds; otherwise it belongs in a
per-kind `attributes` JSON blob. Revisit the split at 50 columns. Directus makes
columns cheap to add but not free to read — every one widens the payload for all
three clients.

### 5.2 Partners — promote capability, keep the coarse kind

`partners.kind` → `partner_kinds`: unchanged.

**New** `partner_capabilities` registry + `partners_capabilities` M2M, seeded
from the 11 `type` values. Multi-valued is the point — a hospital that also runs
a laboratory and a pharmacy currently has to pick one.

Seed, with the cleanups the data demands:

```
doctor · hospital · clinic · laboratory · radiology_center · pharmacy
home_care · dental_center · online_consultation · agency
```
- `centers` (2 rows) — too vague, reclassify by hand
- `type: null` (1 row) — assign
- `medical_tourism_agency` (1) — verify against the `platform` partner

`partners.type` is **retained and dual-written** until all three clients read
capabilities. Contract in Phase 7, not before.

### 5.3 Concepts — new, and the biggest change from v1

The non-sellable half of the model. One collection, kinds inside it.

```
concepts
  slug, status, sort, image, seo
  kind            → concept_kinds
  translations    name, overview, symptoms, when_to_seek_care
  specialties     M2M → specialties
  parent          self-ref (body_system → condition)
  reviewed_by     → clinician (name + credential)
  reviewed_at     date
  review_expires  date

concept_kinds     condition · symptom · body_system · technique
concept_catalog   concept ↔ catalog item
                  relation ∈ treats | diagnoses | screens | prevents | palliates
                  line     ∈ first_line | second_line | adjunct   (nullable)
```

**Why one collection with kinds rather than a `conditions` table:** the intake is
a free-text complaint box. Patients type symptoms as often as conditions. A
symptom is the same shape as a condition — slug, prose, relations to catalog —
and deserves the same machinery, not a second table. `body_system` gives the
navigation hub. This is the same item/concept split the source document proposed,
implemented as a sibling collection instead of a partition column, which is what
Directus can actually express.

**Naming:** kind `condition`, not `disease`. Macrocare sells hair transplants,
dental and cosmetic work — male-pattern baldness and tooth loss are not diseases
but are exactly what patients type.

**Indexability is a filter, not a rule engine:** a concept enters the sitemap
only when `reviewed_by` is set, `review_expires > now()`, and it has ≥3 `treats`
links. Unreviewed concepts stay live for direct traffic, out of the sitemap.

`url_segment`: `conditions` for the condition kind. Symptoms and body systems
start unindexed (`is_website_visible: false`) and are promoted per wave.

### 5.4 Inbox — formalise the discriminator that exists

`inbox.form` already carries it. Create `inbox_kinds`, seed from distinct `form`
values, add `inbox.kind`, backfill, dual-write.

`lead · advisory · partnership · careers · support · complaint`

**The registry carries the routing** — destination inbox, notification template,
SLA, owning team. That is hardcoded today, and it is the functional payoff.

**Regime check:** every kind is transactional, PHI-bearing, hard-deletable,
restricted-role. Invariant holds. ✔

### 5.5 Orders — new, alongside a frozen `bookings`

```
orders
  kind → order_kinds       book | buy | subscribe   (fulfilment mode)
  buyer, beneficiary       may differ — see below
  status, currency, totals
  source_inbox             → inbox (nullable, provenance)

order_lines
  order, catalog_item
  offering                 provenance pointer, NOT a price source
  quoted_price, quoted_currency, quoted_basis, fx_rate, quoted_at
```

**The snapshot rule is why this collection exists.** A coordinator quotes $4,000;
the offering later resolves to $4,500; the patient finds out after booking
travel. With 1,739 live priced offerings this is a present risk.

**`buyer ≠ beneficiary` from day one.** It is the norm here — an adult child pays
for a parent, an employer for staff — and the data already shows the shape:
**35 accounts carry `status='relative'`**, shadow records for people who are
beneficiaries but not users. Do not "fix" those to `active`; that would make
shadow records login-capable.

**Kind is fulfilment mode, not a mirror of catalog kind.** A mixed order — book a
procedure, buy the post-op medication — has to be expressible.

### 5.6 Content — kinds, without concepts

`content_kinds`: `post · guide · faq · destination_page · press`

**Rule: content describes, never establishes.** A post may not create an
accreditation, a price, or a concept→catalog link. "SGH is JCI-accredited" in a
blog post is marketing copy and never renders a badge.

### 5.7 Offerings — deliberately **no kind**

`partners_catalog` gets no discriminator. It gains:

```
price_basis ∈ per_procedure | per_night | per_session | per_unit | per_month
valid_from, valid_to   nullable
```

An offering is always the same thing. What varies is the unit — an attribute, not
a type. Adding a Kind column to 1,739 rows to satisfy symmetry would be
uniformity for its own sake, and `price_basis` is what the quote snapshot
actually needs.

### 5.8 Places and Specialties — hierarchies, not kinds

Both already have parents. Add `place_level ∈ country | region | city | district`
to `governorates` so geographic expansion is explicit rather than implied by
nesting depth.

### 5.9 Settings

Every registry: `catalog_kinds`, `partner_kinds`, `partner_capabilities`,
`concept_kinds`, `inbox_kinds`, `order_kinds`, `content_kinds`, `categories`,
`categories_kinds`. Admin-only, config regime, revisions on, never deleted.

---

## 6. Scale: the sitemap is the binding constraint

Measured on production today:

```
9,917 <loc> entries · 91,176 hreflang alternates · 12.2 MB · ONE flat file
1,290 bytes per URL
```

Google's limits are 50,000 URLs **or 50 MB uncompressed**, whichever comes first.
At 1,290 bytes/URL the **size** limit binds at **~38,700 URLs** — the count limit
is never reached.

Current headroom is ~3.9×. It disappears on geographic expansion, because
destination × treatment is multiplicative: 200 places × 168 treatments = 33,600
URLs ≈ 43 MB, over the limit before conditions or cost pages are counted.

**Required:** `sitemap.xml` becomes an index; children are emitted per
`sitemap_group` from the kind registry (`treatments`, `conditions`, `partners`,
`destinations`, `content`, `advisory`). This must land **before** Phase 6 and
before any geographic expansion — it is a prerequisite, not a cleanup.

---

## 7. Efficiency: the translation rule, made enforceable

The single most repeated defect in this codebase. Four separate queries shipped
without it, and the last one blanked 5-of-7 provider cards in seven locales.

**Rule — every read of a translated collection must, without exception:**
1. filter `deep[…][translations][_filter][languages_code][_in]=<lang>,en-US`
2. select `translations.languages_code` in the field list
3. pass the response through one shared resolver before any `translations[0]`

(2) is what makes (3) work: `preferLocaleTranslation` compares
`languages_code`, so omitting the field makes the reorder a silent no-op that
looks correct in English and fails in Arabic.

**Enforce it with a test, not a convention** — a scan over `src/` that fails CI
when a `deep[...][translations]` filter lacks `,en-US` or a translations field
list lacks `languages_code`. Three of this week's bugs would have been caught at
commit time.

**Editorial scaling:** partners are translated in 2 of 9 locales. Do not author
concepts into all nine. Gate translation on demand — Arabic and English first,
then per-locale as traffic justifies. Nine locales × every new concept is the
dominant editorial cost of this whole plan.

---

## 8. What we deliberately do **not** rename

Being agnostic is a means, not an end. Two names are imperfect and staying:

**`governorates`** holds Hamburg, Dubai and Istanbul, none of which is a
governorate. But the name is only visible to admins and API consumers, all three
clients read it, and the public path already says `/destinations/`. Fix the
*meaning* with `place_level` and the *label* in the UI; skip the rename.

**`partners_catalog`** reads like a junction, and it is one — partner × catalog
item. That is accurate and agnostic. Label it "Offerings" in the UI; leave the
table.

Renaming either costs a coordinated release across web, app and Healsy and
returns nothing a visitor or a search engine can see.

---

## 9. Regime and permissions

Permissions follow the **regime**, not the collection.

| module | writes | history | deletion | PHI | who writes |
|---|---|---|---|---|---|
| Catalog · Partners · Concepts | direct | revisions | never | **no** | staff, compliance |
| Content | draft → publish | revisions | soft | **no** | editors |
| Inbox | direct | audit | **hard** | **yes** | coordinators |
| Orders | direct + snapshot | retained | legal hold | **yes** | coordinators |
| Settings | direct | revisions | never | no | admin |

**Hard rules:**
- PHI may exist **only** in Inbox, Orders and medical records. Never in Catalog,
  Partners, Concepts or Content. Enforced by field-level permission, at write.
- Two-tier erasure in Orders: clinical detail deletable under Art. 17, financial
  line retained pseudonymised under accounting retention.
- Order outcomes may inform partner **display order**. Never partner trust or
  membership — ranking trust by outcomes from orders routed by trust is a cycle.
- An editor who can write Content must not be able to read Inbox.

---

## 10. Migration order

Additive throughout. Nothing renamed or dropped while any client reads it.
**Directus permissions are per-field and one ungranted field rejects the whole
query** — so every new field needs an explicit read grant before any client
selects it.

| phase | work | risk | depends on |
|---|---|---|---|
| **0** | Registry shape: `label`, `icon`, `url_segment`, `route_template`, `sitemap_group` on `catalog_kinds` + `partner_kinds` | none | — |
| **1** | `partner_capabilities` + M2M; seed from `type`; resolve `centers`, the null, the agency | low | 0 |
| **2** | **`concepts` + `concept_kinds` + `concept_catalog`.** Arabic-first wave, gated on indexability | low | — (parallel) |
| **3** | Sitemap index + per-kind children | low | 0 |
| **4** | `inbox_kinds`; backfill from `form`; move notification routing onto the registry | medium | 0 |
| **5** | `orders` + `order_lines` + `order_kinds`; wire website commerce | medium | 0 |
| **6** | `content_kinds` | low | 0 |
| **7** | URL work: `url_segment` live, `/treatments/{slug}` flattened, redirect map diffed against a full crawl, orphans → 410 | **high** | 2, 3 |
| **8** | Contract: retire `partners.type`, `inbox.form`; reconcile `bookings` → `orders` | **high** | mobile release |

**Phase 2 depends on nothing and carries the demand upside** — it can start
immediately and in parallel with everything else.

**Phase 7 comes after 2 and 3** so net-new inventory is indexed before anything
moves, and so the sitemap can survive the churn.

**Phase 8 requires a mobile store release.** Until then `bookings` stays frozen —
no new fields, no new writers — so the two queues cannot diverge further.

---

## 11. Invariants

1. Kind `slug` is an API contract; never renamed. Display lives in translations.
2. A Kind that changes regime is not a Kind — split the collection.
3. Category never appears in a URL. Kind may, via `url_segment`.
4. `order_lines` freezes price; it never reads an offering at render time.
5. Content describes; it never establishes.
6. PHI exists only in Inbox, Orders, medical records.
7. Every translated read: `_in=<lang>,en-US` + select `languages_code` + shared
   resolver. Enforced in CI.
8. No client selects a field before its read permission is granted.
9. Every new indexable URL space ships with its sitemap child, not after.

---

## 12. Out of scope

- Assertion log, trust lattice, lenses, ⊥, epochs. Build when a partner portal or
  registry sync creates genuine multi-source contradiction. 297 staff-curated
  partners is not that, and the machinery would forfeit the Directus admin UI
  that is the reason to use Directus.
- Renaming `/treatments/` → `/procedures/`.
- `catalog.category` → M2M.
- `/destinations/{city}/conditions/{concept}` — doorway pattern for the one page
  type that gains nothing from localisation.
- Renaming `governorates` or `partners_catalog` (§8).
