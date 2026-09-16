# Macrocare — data model, final target

Every figure read from live Directus or the repository. Nothing implemented.

**This document states the TARGET.** It contains no dual-writes, no frozen
collections, no legacy fields and no interim stand-ins. The migration path
(§13) is staged because three clients share one backend — but the destination
is clean, and nothing in §1–§12 is a compromise.

---

## 0. The finding that reframes everything

Macrocare's data model is **not unbuilt. It is half-built and abandoned in four
places**, each time in the same direction this document proposes:

| designed | actual state |
|---|---|
| `catalog_kinds.listing` | **0 rows** — opportunities still live in `partners_opportunities` |
| `catalog_kinds.subscription` | **1 row** (`macrocare-plus`) while 4 partner plans sit in `partners_plans` |
| `catalog_countries` / `governorates_countries` with `priority_score` | **never created** — relevance hardcoded in `src/utils/country/relevance.js` |
| opportunity type → `categories` tagged kind `listing` | **half-migrated**; the code still reads the legacy relation "so a row that has not been re-tagged yet keeps rendering its badge" |

So this is a completion exercise, not a redesign. That matters for confidence:
the shape has already been chosen more than once by people looking at the same
data.

---

## 1. Governing principles

**The four axes.** Collapsing any two is the failure this document prevents.

> **Kind** — what a row *is*. Registry-backed, single, drives schema + URL.
> **Category** — what it's *about*. Editorial, open, never in a URL.
> **Hierarchy** — what *contains* it. `parent` self-reference.
> **Capability** — what it can *do*. Open, multiple.

**Kind misuse test.** If a Kind value changes *who may read the row*, *how long
it is retained*, or *whether it carries PHI* — it is not a Kind, it is a
different collection.

**Absorption test.** If a collection is one Kind of an existing main, it is not a
collection — it is rows.

**Registry authority.** Anything all three clients must agree on lives on a
registry row, never in client code (§4).

**One relation for commerce.** Partner × catalog item × price. Every commercial
record in the platform is that relation or an order against it (§5).

---

## 2. Verified current state

| collection | rows | note |
|---|---|---|
| `catalog` | 168 | treatment 149 · app_service 17 · subscription 1 · meta 1 |
| `catalog_kinds` | 7 | 2 of them empty |
| `categories` / `categories_kinds` | 23 / 34 | |
| `partners` | 297 (295 top-level) | `kind`(4) **+** `type` free enum (Directus defines 14, 11 in use) · has `parent`, `branches`, `address` · **zero trust fields** |
| `partners_catalog` | 1,739 | the offering |
| `partners_opportunities` | — | **also an offering**, different field set |
| `partners_specialties` | 2,907 | |
| `partners_plans` | 4 | Macrocare selling **to** partners |
| `advisory_experts` | — | person-shaped, partner-shaped |
| `specialties` | 55 | hierarchical |
| `countries` / `governorates` / `districts` | 249 / 53 / 55 | **three tables, one tree** |
| `blogs` / `blogs_categories` | 241 / — | |
| `inbox` | ~2,066 | `form` free string |
| `bookings`, `medical_records`, `channels` | — | token-gated |

**Translation coverage is uneven and has caused an outage-class bug:** catalog
carries 9 locales; **partners carry en-US and ar-SA only — zero rows in the other
seven**, which blanked 5-of-7 provider cards on `/de`, `/tr`, `/fr`.

---

## 3. Target collections

```
CATALOG        catalog · catalog_kinds · categories · categories_kinds
CONCEPTS       concepts · concept_kinds · concept_catalog
PARTNERS       partners · partner_kinds · partner_capabilities
               partners_capabilities · partners_specialties
               accreditations · accreditation_bodies · reviews
OFFERINGS      offerings                      ← one commerce relation
PLACES         places · place_levels          ← one tree
DEMAND         catalog_places · concept_places  (priority_score)
INBOX          inbox · inbox_kinds
ORDERS         orders · order_lines · order_kinds
PEOPLE         people · people_kinds
CONTENT        content · content_kinds
CLINICAL       medical_records               ← separate regime, never absorbed
SETTINGS       every registry · specialties · languages · seo
```

**Deleted by absorption:** `partners_catalog` → `offerings` ·
`partners_opportunities` → `offerings` · `partners_plans` → `offerings` ·
`advisory_experts` → `partners` · `blogs` → `content` · `blogs_categories` →
`categories` · `countries` + `governorates` + `districts` → `places` ·
`bookings` → `orders` · `channels` → `partners`.

**Deleted from the frontend:** `partnerTypeRegistry.js` (§4.2) and
`COUNTRY_CATEGORY_PRIORITY` in `country/relevance.js` (§6).

---

## 4. Registries — the client contract

### 4.1 Shape

`slug` · `translations.label`/`.plural` · `icon` · `sort` · `status` ·
`is_website_visible` · `url_segment` · `route_template` · `sitemap_group` ·
`allowed_categories` (M2M) · `required_fields` (json)

`slug` is an API contract. Never renamed; display text lives in translations.

### 4.2 Registries carry the rendering contract, not just the label

`src/utils/partnerTypeRegistry.js` currently holds, **in one client**, for each
of the 14 `partners.type` values: `labelKey`, `isPerson`, `layout` (person vs
org page), `schemaType` (schema.org `@type`), and whether
`isAcceptingNewPatients` may be asserted. Its own header records that this
knowledge previously lived in five places that disagreed, and that a missed one
"degraded silently — raw enum string in the UI, wrong markup".

That was the right fix at the wrong layer. The app and Healsy each need the same
semantics and would each need their own copy, free to drift.

**`partner_capabilities` therefore carries:**

```
slug · translations.label · icon · sort
is_person      bool     individual vs organisation → layout and image treatment
layout         enum     person | org
schema_type    string   schema.org @type (Physician, Hospital, Pharmacy, …)
asserts_accepting_patients  bool
```

`partnerTypeRegistry.js` is then **deleted**, not cached. Same rule for every
registry: if two clients must agree on it, it is a row.

---

## 5. Commerce — one relation

> **Partner × catalog item × price.** Every commercial record is this relation,
> or an order against it.

```
offerings
  partner        → partners          the branch that delivers or sells
  catalog_item   → catalog           what is offered
  price · currency
  price_basis ∈ per_procedure | per_session | per_night | per_unit
                | per_month | asking
  valid_from · valid_to
  attributes     json                kind-specific extras
  status · translations
```

**No `offering_kinds` registry.** An offering's nature is fully determined by
`offering.catalog_item.kind` — inherited, never stored. Storing it would create a
denormalisation that can disagree with itself, and *"all sale listings"* is
already answerable as `offerings where catalog_item.kind = 'listing'`.

This one relation absorbs three tables:

| today | becomes |
|---|---|
| `partners_catalog` (1,739) | offerings of `treatment` / `diagnostic` items |
| `partners_opportunities` | offerings of `listing` items — partner is the **seller**, `price_basis='asking'`, financials in `attributes` |
| `partners_plans` (4) | offerings of `subscription` items by the **platform** partner |

**Why `partners_plans` belongs here:** those 4 rows are Macrocare selling to
partners. `partner_kinds.platform` exists with exactly **one** row — Macrocare
itself. So the platform is a partner, its plans are catalog items, and their
prices are offerings. Nothing special is required.

That also resolves a split the data shows today: `macrocare-plus` is a
`subscription` catalog item sold to patients, while the 4 partner plans sit in
their own table. **Same shape, two places.** After absorption they differ only by
`catalog.audience`.

**`catalog.audience ∈ patient | partner | both`** is therefore a required new
field. "Doctors Premium Package" is inherently partner-facing and must never
surface in a patient search.

**Catalog holds TYPES; offerings hold INSTANCES.** "Hair Transplant" is a type
offered by twenty partners; one Istanbul clinic for sale with its financials is
one offering of the type "clinic acquisition". An opportunity was never a catalog
item.

---

## 6. Demand — country relevance becomes data

`src/utils/country/relevance.js` hardcodes `COUNTRY_CATEGORY_PRIORITY`: six
countries × six category slugs, matched to Directus by string. Its own comment
calls it *"an interim stand-in for a data-driven engine: Phase 2 replaces it with
the `catalog_countries` / `governorates_countries` junctions (priority_score)"*.

Three faults, all structural:
1. Editorial judgement lives in a JS file only a developer can change.
2. It is coupled to category slugs by string — renaming a category silently
   empties a country's homepage.
3. Only one client has it. The app and Healsy cannot personalise at all.

**Target:**

```
catalog_places    catalog_item · place · priority_score · source ∈ editorial|demand
concept_places    concept      · place · priority_score · source
```

`source` distinguishes a curator's judgement from a score computed off lead
history (`inbox.country_of_residence` × interest). Both are legitimate; conflating
them means you can never recompute one without destroying the other.

The hardcoded map is **deleted**, seeded once into `catalog_places` as
`source='editorial'`.

---

## 7. Places — one tree, not three tables

`countries` (249) + `governorates` (53) + `districts` (55) are one hierarchy
split across three collections. `governorates` also holds Hamburg, Dubai and
Istanbul, none of which is a governorate — an Egypt-specific term on a
five-country platform.

```
places
  slug · parent → places · place_level → place_levels
  iso_code (country level) · status · is_featured
  translations · seo · gallery
place_levels   country · region · city · district
```

One tree, arbitrary depth, no term that presumes a jurisdiction. Specialties
likewise stay a hierarchy with `parent` — neither gets a Kind.

---

## 8. Catalog and concepts

### 8.0 The taxonomy defect — `categories` holds two axes

**Verified:** `cardiology` and `rehabilitation-therapy` exist as *both* a
category and a specialty slug. Five more near-collide:
`oncology-cancer-treatments ~ oncology`,
`ophthalmology-and-vision-care ~ ophthalmology`,
`specialized-pediatric-care ~ pediatric`,
`cardiology ~ interventional-cardiology`, `~ non-interventional-cardiology`.

**Seven of 23 categories shadow the specialty axis.** They are two parallel
taxonomies over the same clinical discipline, attached to different entities,
with no link between them:

```
catalog  → category    (23, editorial)      ← discipline AND modality, mixed
partner  → specialty   (2,907)
concept  → specialty
```

A patient clicking "Cardiology" lands in one of two universes depending on which
page they came from. That is the live `/specialties/cardiology` versus
`/treatments/cardiology/…` split — **and it is also keyword cannibalisation**:
two indexable pages competing for one term, which no amount of URL flattening
fixes because the duplication is in the data, not the routes.

It also undermines §8.1's own instrument. Using `category` as the authoritative
signal for `kind` is only sound if categories are one axis. They are three:

| axis | examples | belongs on |
|---|---|---|
| **discipline** | cardiology · oncology · ophthalmology · orthopaedics · paediatric · fertility · mental-health · dental | **`specialties`** |
| **modality / merchandising** | advanced-surgery · cosmetic-and-aesthetic · wellness-and-preventive | **`categories`** |
| **kind** | advanced-diagnostics · homecare-services · medical-assistance | **`catalog_kinds`** — these are not groupings at all, they name what the item *is* |

**Target:** `catalog` gains `specialties` M2M — one vocabulary shared with
partners and concepts. `categories` shrinks to genuine merchandising groups.
Categories in the third row dissolve into kinds entirely.

**This runs inside phase R, not after.** Reclassification then reads discipline
from specialty and modality from category and gets *more* reliable — and doing
it later means reclassifying twice.

### 8.1 Catalog

Already agnostic and already carrying commerce fields (`sku`, `gtin`, `brand`,
`model`, `udi`, `regulatory_class`, `billing_interval`, `trial_days`,
`warranty_months`). Add `audience` (§5) and `codes` (§10.1).

| kind | url_segment | audience | public |
|---|---|---|---|
| `treatment` | `treatments` | patient | yes |
| `diagnostic` | `diagnostics` | patient | yes |
| `service` | `services` | patient | yes |
| `drug` · `product` · `device` | `drugs` · `products` · `devices` | patient | when populated |
| `listing` | `opportunities` | partner | yes |
| `subscription` | — | both | no |
| `digital_service` | — | patient | no |

`digital_service` replaces `app_service`: **a slug must not name a client.** That
row will one day sell on the website.

`catalog.category` stays single-valued — every row has exactly one.

**Reclassification (§13, phase R).** `kind=treatment` currently means "catalog
item", because it was the only kind when the rows were written. Slug text cannot
drive the fix — a keyword test over all 149 matched *trans**plan**t* on "plan"
and *in**visa**lign* on "visa", roughly one flag in six wrong. **Category is the
reliable signal:**

| categories | items | disposition |
|---|---|---|
| surgery · cosmetic · dental · cardiology · oncology · ophthalmology · paediatric · orthopaedics · fertility · rehab · mental-health | **124** | stay `treatment` |
| advanced-diagnostics | 12 | → `diagnostic` |
| wellness-and-preventive-care | 9 | **mixed** — IV drips are drug delivery |
| homecare · medical-assistance | 2 | → `service` |
| (none) | 2 | in a *draft* category — separate defect |

**≈25 need human judgement, not 149.** `categories_kinds` is the instrument:
declare which kinds a category permits and violations become a query, not a
guess — and the constraint stops the drift recurring.

### 8.2 Concepts

```
concepts
  kind → concept_kinds     condition · symptom · body_system · technique
  slug · status · sort · image · seo · parent
  specialties  M2M         codes (§10.1)
  aliases      json        [{ locale, term, source: patient|clinical|colloquial }]
  translations             name · overview · symptoms · when_to_seek_care
  reviewed_by → partners (kind practitioner) · reviewed_at · review_expires

concept_catalog
  concept · catalog_item
  relation ∈ treats | diagnoses | screens | prevents | palliates
  line     ∈ first_line | second_line | adjunct
```

**Aliases are load-bearing.** The intake is a free-text complaint box. Patients
type *"boob job"*, *"تجميل الأنف"*, *"water on the knee"* — never *"augmentation
mammoplasty"*. Without a multilingual alias array, complaint → concept never
matches and the routing payoff evaporates. This field decides whether concepts
are a product feature or just more pages.

**`relation` is equally load-bearing.** An angiogram *diagnoses*; a TAVI
*treats*; a statin *prevents*. One undifferentiated "belongs to" is exactly how a
diagnostic test ends up filed as a treatment.

Kind is `condition`, not `disease` — male-pattern baldness and tooth loss are not
diseases but are what patients type.

**Indexability is a filter:** into the sitemap only when `reviewed_by` is set,
`review_expires > now()`, and ≥3 `treats` links exist.

---

## 9. Partners, trust, people

### 9.1 Partners

`kind` ∈ `practitioner` · `care_provider` · `advisor` · `channel` · `platform`.
`advisor` absorbs `advisory_experts`; `channel` absorbs `channels`. Both already
have a kind slot waiting.

`partners_capabilities` M2M → `partner_capabilities` (§4.2), **multi-valued** — a
hospital that also runs a laboratory and a pharmacy must not have to pick one.
`partners.type` is deleted.

**Location works differently for organisations and practitioners, and both are
needed.**

`parent` / `branches` are the organisation axis: a chain's Cairo and Alexandria
sites are two partner rows, each with its own address and offerings. Price varies
by branch because the branch is a partner.

**That breaks for practitioners.** `parent` is single-valued, so a surgeon
operating at three hospitals is unrepresentable — and the site already shows the
symptom: a doctor listed under one hospital while placed in a different city.

```
partner_affiliations
  practitioner → partners (kind practitioner)
  facility     → partners (kind care_provider)
  place        → places
  role · valid_from · valid_to
```

So the rule is: **an offering's location is the facility where it is delivered** —
the branch for an organisation, the affiliation for a practitioner. The earlier
claim that "offerings need no location column" holds only for organisations;
`offerings.at_partner` (nullable, → the facility) closes it for practitioners
without duplicating the offering per site.

Absorbed from `advisory_experts`: `years_experience`, `linkedin_url` — as true of
a surgeon as of an M&A advisor.

### 9.2 Accreditation — the gap behind live claims

**`partners` has 23 fields and not one records accreditation, certification,
licence or rating.** The site publishes 16 JCI/ISO and board-certification
claims. For a medical tourism platform that is simultaneously the primary trust
signal and — asserted without evidence — a legal exposure.

```
accreditations
  partner → partners · body → accreditation_bodies
  identifier · scope · valid_from · valid_to
  evidence  file            the certificate itself
  verified_by · verified_at
```

**A badge renders only from a row here with `valid_to > now()` and an `evidence`
file.** Never from marketing copy, never from a boolean. Until a row exists, the
claim comes off the site. Same principle as concept indexability: evidence gates
publication.

`reviews` hangs off partners the same way and feeds **display order only** —
never trust, never membership (§12.6).

### 9.3 People

Unmodeled today, and the data shows the shape: **126 of 2,061 inbox rows** match
an account by email or phone, and **35 accounts carry `status='relative'`** —
shadow records for beneficiaries who are not users.

```
people
  kind → people_kinds   lead · patient · beneficiary · buyer · staff
  email · phone (hashed index for matching) · linked_user → directus_users
  verified bool
inbox.person → people
orders.buyer / orders.beneficiary → people
```

**Never auto-link on an unverified match.** Linking 126 rows on email alone could
show one patient another's enquiry. A match becomes a link only via a verified
channel. **Do not "fix" the 35 `relative` accounts to `active`** — that would
make shadow records login-capable.

---

## 10. Cross-cutting

### 10.1 Standard codes

```
concepts.codes  [{ system: icd10|icd11|snomed, code }]
catalog.codes   [{ system: cpt|snomed|atc|gtin, code }]
```

Cheap now, expensive across 168 items and N concepts later. They make the data
interoperable rather than Macrocare-shaped — insurer pre-authorisation, EMR
exchange, Healsy — and immediately deduplicate concepts during authoring.

### 10.2 Inbox, orders, content

`inbox_kinds` — `lead · advisory · partnership · careers · support · complaint` —
**carries the routing**: destination inbox, notification template, SLA, owning
team, all hardcoded today. `inbox.form` is deleted.

`orders` / `order_lines` / `order_kinds` (`book · buy · subscribe` — fulfilment
mode, not a mirror of catalog kind, so a mixed order is expressible).

**`order_lines` freezes price and FX.** A coordinator quotes $4,000; the offering
later resolves to $4,500; the patient discovers it after booking travel. With
1,739 live priced offerings that is a present risk. `offering` is retained only
as a provenance pointer, never read at render.

`content_kinds` — `post · guide · faq · place_guide · press`. `place_guide`
replaces `destination_page`: content kinds must not encode routes; that is
`url_segment`'s job. **Content describes; it never establishes** — a post may not
create an accreditation, a price, or a concept→catalog link.

### 10.3 Field spine

Every entity collection, so a new one is learnable on sight:

```
slug · status · sort · translations · seo · image
kind → <entity>_kinds     where polymorphic
parent                     where hierarchical
valid_from / valid_to      where time-bounded
attributes json            kind-specific long tail
```

Money is always **`price` · `currency` · `price_basis`**. `amount_usd` and its
siblings disappear — a column that hardcodes a currency in its name cannot
survive a second one, and `partners_opportunities` has three.

---

## 11. Internationalisation and indexing

### 11.1 The translation rule, enforced in CI

The most repeated defect in this codebase — four queries shipped without it, the
last blanking 5-of-7 provider cards in seven locales.

Every read of a translated collection must: filter
`languages_code][_in]=<lang>,en-US`, **select `translations.languages_code`**, and
pass through one shared resolver before any `translations[0]`. The second step is
what makes the third work — the resolver compares `languages_code`, so omitting
it makes the reorder a silent no-op that looks correct in English.

**A CI scan fails the build** when a `deep[...][translations]` filter lacks
`,en-US` or a field list lacks `languages_code`. Three of this week's bugs would
have been caught at commit time.

### 11.2 hreflang follows actual coverage

Partners exist in 2 locales; every partner URL advertises 9 alternates, seven
pointing at pages that render an English fallback. That is a false signal
independent of size. Emit an alternate only where a translation row exists.

Be accurate about the size effect: this trims perhaps 5–10%, not half — most
alternates belong to destination × treatment pages that genuinely are translated.
**It is a correctness fix, not the scale fix.**

### 11.3 The sitemap index is the scale fix

Measured: **9,917 URLs · 91,176 alternates · 12.2 MB · one flat file · 1,290
bytes per URL.** Google caps at 50,000 URLs **or 50 MB** — at that byte weight the
**size** limit binds at **~38,700 URLs**; the count limit is never reached.

Headroom is ~3.9× and disappears on geographic expansion, because place ×
treatment is multiplicative: 200 places × 149 treatments ≈ 29,800 URLs ≈ 38 MB,
at the ceiling before one concept page exists.

`sitemap.xml` becomes an index; children emit per `sitemap_group`.

### 11.4 Editorial scaling

Partners are translated in 2 of 9 locales. Do not author concepts into all nine —
Arabic and English first, further locales as traffic justifies. Nine locales ×
every new concept is the dominant editorial cost of this plan.

---

## 12. Regime, permissions, invariants

| module | writes | history | deletion | PHI |
|---|---|---|---|---|
| Catalog · Concepts · Partners · Offerings · Places · Accreditations | direct | revisions | never | **no** |
| Content | draft → publish | revisions | soft | **no** |
| Inbox · People | direct | audit | **hard** | **yes** |
| Orders | direct + snapshot | retained | legal hold | **yes** |
| Medical records | direct | audit | hard | **yes** |
| Settings | direct | revisions | never | no |

1. Kind `slug` is an API contract. Never renamed.
2. A Kind that changes regime is not a Kind — split the collection.
3. Category never appears in a URL. Kind may, via `url_segment`.
4. `order_lines` freezes price and FX; never reads an offering at render.
5. Content describes; it never establishes.
6. Order outcomes inform partner **display order** only — never trust or
   membership. Trust ranked by outcomes from orders routed by trust is a cycle.
7. PHI exists only in Inbox, People, Orders, medical records.
8. A badge renders only from an accreditation row with valid dates and evidence.
9. Identity links only on a verified channel.
10. Every translated read: `_in` + `languages_code` + shared resolver. CI-enforced.
11. Anything two clients must agree on is a registry row, not client code.
12. Every new indexable URL space ships with its sitemap child, not after.

---

## 13. Migration path

### 13.0 The deletion mechanism — build this before phase A

§0 records four migrations that were designed, started and abandoned. **The cause
was the same every time: a client still read the old shape, and nobody could
prove otherwise, so the legacy relation stayed** — *"so a row that has not been
re-tagged yet keeps rendering its badge."*

Phases L and M carry exactly that coupling. Declaring "M is not optional" is an
assertion, and an assertion is what failed four times. It needs a mechanism.

**The root problem is that no one knows what each client reads.** Three clients,
one backend, per-field permissions, and no manifest. Deletion is therefore never
provably safe, so it never happens.

```
deprecations                     ← a Directus collection
  target        collection or collection.field
  superseded_by
  status ∈ announced | clients_migrated | deleted
  web_released · app_released · healsy_released   (bool per client)
```

**Rules:**
1. A phase is not done until its deletion is done. Deletion is in the DoD, not a
   follow-up ticket.
2. Each client's CI asserts it references nothing whose status is
   `clients_migrated`, and flips its own flag when it ships.
3. Deletion is permitted only when all three flags are true.
4. A CI check fails the build if a superseded collection still has rows.

Without this, **this document becomes the fifth entry in its own §0 table.**

### 13.1 Path

The target has no legacy. The **path** is staged only because three clients share
one backend and Directus permissions are per-field — one ungranted field rejects
an entire query.

| # | phase | risk | depends |
|---|---|---|---|
| **A** | Registry shape + rendering contract on `catalog_kinds`, `partner_kinds`, `partner_capabilities` | none | — |
| **B** | `partner_capabilities` + M2M; seed from `type`; resolve the 4 dirty rows | low | A |
| **C** | `accreditations` + bodies. **Two steps: backfill every claim that has evidence FIRST, remove the residue second** | low technical / **high commercial** | — |
| **D** | `concepts` + `concept_catalog` + aliases + codes; Arabic-first wave | low | — |
| **R** | **Reclassification** — add `diagnostic`/`service`; set `categories_kinds`; review ~25 items | medium | A |
| **E** | `places` — merge countries/governorates/districts into one tree | medium | A |
| **F** | `catalog_places` / `concept_places`; seed the hardcoded map; **delete `relevance.js` constants** | low | E |
| **G** | `offerings` — absorb `partners_catalog` + `partners_opportunities` + `partners_plans`; add `audience` | medium | A, R |
| **H** | `advisory_experts` → partners; `channels` → partners; `blogs` → content | medium | A |
| **I** | `inbox_kinds` + routing; `people` + verified linking | medium | A |
| **J** | `orders` + `order_lines`; absorb `bookings` | **high** | I, **mobile release** |
| **K** | Sitemap index + hreflang coverage gating | low | A |
| **L** | URL work: `url_segment` live, flatten, redirect map diffed against a crawl, orphans → 410 | **high** | D, R, **G, H**, K |
| **M** | **Delete**: `partners.type`, `inbox.form`, `partnerTypeRegistry.js`, `COUNTRY_CATEGORY_PRIORITY`, and every absorbed collection | medium | all |

**C, D and R depend on nothing** and can run in parallel. **C removes a live
compliance exposure** and should not wait behind schema work.

**L is last before M.** Kind drives `url_segment`, so R must precede it — but so
must G and H: absorbing opportunities changes the entity behind an opportunity
URL, and absorbing `blogs` moves routing onto `content_kinds.url_segment`. Any
of the three landing after L would redirect the same pages a second time and
spend the equity the first redirect preserved.

**C ships in two steps, not one.** Removing 16 accreditation claims is a trivial
schema change and a serious trust-signal loss. Backfill every claim that has
evidence, deploy, then remove the residue — the site must never go from 16
badges to zero in a single release.

**J is the only phase gated on a mobile store release.** Until it lands,
`bookings` is untouched — but it is not a permanent fixture, and no new field or
writer is added to it.

**M is not optional.** A migration that leaves both shapes in place has not
migrated; it has forked.

---

## 14. Deliberately not doing

- **Assertion log, trust lattice, lenses, ⊥, epochs.** Build when a partner
  portal or registry sync creates genuine multi-source contradiction. 297
  staff-curated partners is not that, and the machinery would forfeit the
  Directus admin UI that is the reason to use Directus.
- **Renaming `/treatments/` → `/procedures/`.** Patient vocabulary wins over
  model vocabulary; nine locales already say "treatment".
- **`catalog.category` → M2M.** Every row has exactly one.
- **`/places/{city}/conditions/{concept}`.** Doorway pattern for the one page
  type that gains nothing from localisation.
- **Absorbing `medical_records`.** Different regime — PHI, retention. Folding it
  in would violate the Kind misuse test the model rests on.

---

## 15. Corrections applied from review

Nine modelling defects, each verified or conceded:

**a · `audience` is a new forgettable filter.** §11.1 records four queries that
shipped without the translation filter; `audience` is the identical failure class
with a worse blast radius — a partner plan surfacing in a patient search. **The
CI scan is extended: any `catalog` read reachable from a patient route must
constrain `audience`.** Same gate, same commit as the translation rule.

**b · A translation row existing ≠ translated.** Directus writes an empty row the
moment an editor opens a locale tab. An empty `ar-SA` row *beats* the `en-US`
fallback in the resolver, and §11.2 would emit an hreflang alternate for it. So
**the resolver and hreflang both test required fields non-empty, not row
presence.** Probable live instance: partners hold 297 `ar-SA` rows against 296
`en-US` — one more Arabic row than English.

**c · Money in `attributes` contradicted §10.3.** This document deletes
`amount_usd` for hardcoding a currency, then puts opportunity financials into
untyped json. **Listing financials are `{ value, currency }` pairs**, never bare
numbers.

**d · `catalog_places` had no read rule.** Separating `editorial` from `demand` is
right, but nothing said which wins. **Editorial overrides demand where present;
demand orders within editorial ties.**

**e · Cross-partner comparison needs FX.** `price · currency` native is correct
for contract fidelity, but "starting from $900" across 1,739 offerings in mixed
currencies requires conversion, and the rate needs its own validity. **An `fx`
table with `valid_from/to`; conversion at render, never materialised per
currency.** `order_lines.fx_rate` stamps from it.

**f · `price_basis` and `relation` were bare enums.** Invariant 11 says anything
two clients must agree on is a registry row. **`price_basis` becomes
`catalog_kinds.allowed_price_bases`; `concept_catalog.relation` becomes a
registry.**

**g · `reviewed_by → partners` is deliberate, and the reason must be stated.**
Pointing it at `people` would make Content — never deleted — depend on a
hard-delete PHI collection. **Consequence: in-house clinical reviewers need
partner rows under the `platform` parent.** Without that, the first staff
reviewer breaks the E-E-A-T markup.

**h · `catalog.meta` (1 row) had no disposition** — one row, one kind, unaddressed:
precisely the profile of the four abandoned migrations in §0. **Named now:
retired. Its row is reclassified in phase R and the kind is deleted in M.**

**i · Multi-affiliation** — §9.1, resolved with `partner_affiliations`.

### Reconciliations

- **`inbox` 2,066 vs 2,061** — different denominators at different times; 2,061
  was the earlier identity audit, 2,066 a later live count. Neither is wrong; the
  identity figure (126 matches) is against 2,061.
- **`catalog_kinds` = 7**: treatment · app_service · subscription · product ·
  device · meta · listing. The two empty ones are **`listing` and `product`**;
  `device` is empty too. `app_service → digital_service`, `meta` retired (h).
- **`places.slug` is unique per parent, not globally.** Georgia-the-country and
  Georgia-the-region must coexist, and Hamburg currently sits in `governorates`.
  URLs therefore carry the path, not a bare slug, wherever ambiguity is possible.
- **Depth:** §7's "arbitrary depth" was loose. `place_levels` is a **fixed
  four-value registry** (country · region · city · district); nesting is
  arbitrary *within* those levels, not beyond them.
