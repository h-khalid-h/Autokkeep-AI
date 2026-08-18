# Corebase × Macrocare — Review, Enhancement, and Execution Plan

**The request:** review and enhance the Corebase/Macrocare brainstorming (a long multi-round
architecture conversation), then execute: fresh Directus latest, the validated data model,
two new repos cloned from the current codebase, a participants dashboard, production data
migrated, and Corebase pushed to its own repo for reuse beyond Macrocare.

**Reviewed 2026-08-18 against the live system** — not in the abstract. The reviewer has the
advantage the brainstorm lacked: two days inside the real data (822 partners, ~250 catalog
rows, ~1,700 visible priced offers, 12 Kinds, 9 locales, 13k sitemap URLs) and the operating
history of what broke and why.

---

## 1. Verdict: what the brainstorm got RIGHT

### 1.1 The taxonomy converged on what production already runs

The brainstorm's final customer taxonomy —
**Treatments · Diagnostics (Imaging + Tests) · Medicines · Services · Places · Devices · Programs**
— maps almost one-to-one onto the production `catalog_kinds` registry that was hardened on
2026-08-17/18:

| Brainstorm (final) | Production today | Notes |
|---|---|---|
| Treatment | `treatment` (188 pub) | identical |
| Diagnostic → Imaging/Tests | `diagnostic` (27 pub) | subtype (imaging/test/screening/monitoring) is genuinely NEW |
| Medicine | `medication` (10 pub) | identical; per-Kind fields already exist |
| Service | `service` + `app_service` + `emergency` | consolidation direction correct |
| Device / Technology | `device` + `equipment` + `product` | family grouping correct |
| Place | **`partners` + branches** | the brainstorm re-derived the supply side we already have |
| Program | — | genuinely missing today — REAL addition |
| ~~Properties~~ → attributes | `property` kind = advisory asset listings | different thing; brainstorm's point still stands for UX |

**This is the strongest possible validation.** An independent reasoning process, starting
from patient intent, arrived at the shape the running system evolved into through contact
with real data. It also means "build the validated version" is a *refactor with four real
additions*, not an invention — which collapses the migration risk.

### 1.2 Resource ≠ Offer ≠ Availability — validated, two-thirds already live

- Resource = `catalog` (global item identity) ✅ live
- Offer = `partners_catalog` (provider × resource × price) ✅ live
- Availability = genuinely new; production has no scheduling at all.

### 1.3 Adopted additions (each solves a measured, real gap)

1. **Programs as compositions** — one `resource_relationships` table (includes/requires/
   related/substitutes) gives programs, cross-sell and dependency semantics without a graph DB.
2. **Claims / Evidence / Verification** — the 2026-08-17 audit found partners have **no
   accreditation field at all** and "JCI-accredited" claims were unevidenceable. This is the
   fix, and it is small: two collections.
3. **Intent as first-class** — production's `inbox` (leads) *are* intents. The brainstorm
   formalizes the thing that already earns the money. Renamed and enriched, not invented.
4. **Journey + events** — the operational spine the dashboard needs (lead → consult →
   treatment → outcome), as *data*, not as a workflow engine.
5. **Markets + Places** — clean country/currency/locale layer; `governorates/districts`
   become typed places under markets. "Places, not Properties" adopted for UX naming.
6. **Concepts** — categories + specialties + (new) modalities/body-sites unify under one
   typed vocabulary instead of two parallel collections.

---

## 2. Verdict: what must be PRUNED, and why

### 2.1 The 44-collection EAV/triple-store kernel — rejected for v1

`cb_entities` (universal identity anchor), `cb_attribute_values` (EAV), `cb_relationships`
as the primary join mechanism, plus **affordances, policy evaluations, state machines,
journey pattern nodes/dependencies as database tables**.

Why rejected, concretely:

- **It destroys what Directus is for.** Directus's value is collection-per-entity editing,
  native M2O/O2M/M2M, per-field permissions, translations interfaces. A triple-store forces
  operators to edit `subject_id / predicate_id / object_id` rows and the brainstorm itself
  concedes this ("this deserves a custom interface").
- **It destroys referential integrity.** A generic `object → cb_entities` FK cannot enforce
  "an offer must point at a resource". The per-field permission failure mode we live with
  daily gets strictly worse when everything is one polymorphic table.
- **Affordance is a computation, not a row.** Storing computed possibilities in the CMS is
  cache invalidation as a database. The brainstorm's own best insight — *reality + intent →
  affordance, recomputed after every event* — argues against persisting them in v1.
- **Policy engine / state machines / agent runtime / Temporal** — these are v3 services for
  a booking platform with real availability. Today there is no availability data at all.
  Building the engine before the data it evaluates is the exact inversion of "validated".
- **Scale honesty:** ~250 resources, ~820 organizations. The EAV pattern solves problems
  that appear at 10⁶ heterogeneous entities, at the cost of problems that appear immediately.

**Kept from the kernel's *ideas*:** the Concept/Resource/Instance distinction, claims-vs-
verified-facts, append-only events, global-identity/local-manifestation — all expressible in
typed collections.

### 2.2 The rewrite rail

The prompt says "safely" first, and production is a live revenue surface (green CI, smoke,
13k indexed URLs, working lead flow). Therefore three hard rails, non-negotiable:

1. **Production is read-only** to this entire effort. The migration GETs; it never writes.
2. **No cutover without explicit owner sign-off.** The new stack is built and verified in
   parallel. DNS/env flips are a named checkpoint, not a side effect.
3. **No PII in git.** Migrated lead data (intents) lives only in the local instance DB;
   volumes are gitignored; the corebase repo ships schema + scripts, never data.

---

## 3. Corebase v1 — the enhanced, buildable model

**Corebase v1 is a domain-neutral semantic commerce kernel implemented as ~22 typed,
Directus-native collections**, plus seed + migration tooling. It is reusable beyond
healthcare (the requested property): nothing in the kernel names medicine.

### Kernel (domain-neutral)

| Collection | Purpose | Migrated from |
|---|---|---|
| `languages` | locale registry (9) | locale set |
| `markets` | country/currency/locale/timezone | countries |
| `places` (+tr) | typed geography: country→city→district | governorates, districts, countries |
| `concepts` (+tr) | typed vocabulary: category, specialty, modality, body_site… | categories, specialties |
| `resource_types` | the Kind registry + UX flags + schema.org type | catalog_kinds |
| `resources` (+tr) | the catalog; wide per-type fields with conditional groups | catalog |
| `resource_relationships` | includes/requires/related/substitutes/follows | — (new; enables Programs) |
| `organizations` (+tr) | provider orgs (hospitals, pharmacies, insurers…) | partners (root, non-person) |
| `people` (+tr) | practitioners — **no longer partner rows** | partners type=doctor (241) |
| `facilities` (+tr) | org × place branches | partners with parent (472) |
| `offers` | org/person × resource × market × price | partners_catalog |
| `availability` | schema-ready, empty in v1 | — (new) |
| `claims` | assertions about org/person/facility/resource (M2A subject) | — (new) |
| `evidence` | documents/sources backing a claim + verification status | — (new) |
| `intents` | demand: raw statement + contact + attribution | inbox (leads) |
| `journeys` | one subject's progression; state | — (new, seeded from intents) |
| `journey_events` | append-only events | — (new) |
| `posts` (+tr) | content | blogs |

Deliberate v1 exclusions (documented, not forgotten): affordance/policy/state tables
(computations/services), medicine market-products+inventory split (10 medications don't
justify three tables yet — fields on resources + offers carry it), files/asset migration
(phase-2 script; `legacy_image` reference kept per row), SEO rows (belong to the web
adaptation phase).

### The four Corebase invariants (adopted from the brainstorm, enforceable in v1)

1. Global identity is shared; local manifestation is contextual (resource vs offer×market).
2. Resource ≠ Offer ≠ Availability.
3. A claim is not a fact until evidence verifies it.
4. Events are append-only; state is a projection.

---

## 4. Execution plan (staged, each stage verified)

| # | Stage | Verification | Status |
|---|---|---|---|
| 1 | This review + decision docs, committed | doc in repo | this session |
| 2 | `corebase` repo: docker-compose (Directus **latest** + Postgres 16), schema-as-code, seed | instance boots; collections present via API | this session |
| 3 | Migration: production → Corebase, **GET-only** | row counts vs prod; Arabic mangling check; FK integrity | this session |
| 4 | GitHub: `corebase`, `macrocare-platform-web`, `macrocare-platform-app` (private) | repos exist, pushed | this session |
| 5 | Dashboard v1 = configured Directus (roles, presets; operational priority) | operator role usable | this session (config) |
| 6 | Web adaptation: clone reads Corebase via an adapter layer; parity smoke | 55-route smoke green against Corebase | next sessions |
| 7 | App adaptation (Flutter → Corebase endpoints) | emergency screen + services parity | next sessions |
| 8 | Content/data enrichment in Corebase (subtypes, programs, claims) | per-item | continuous |
| 9 | **Cutover** — owner sign-off checkpoint | explicit approval | gated |

Priorities honored: dashboard = operational (Directus-first, custom portal later); website =
traffic/demand (nothing regresses — production untouched until parity is proven); app =
engagement/recurring revenue (adaptation phase, after backend verified).

---

## 5. What "enhance" changed in the prompt, in one list

1. "Build the validated version" → **validated against live data**, not against the
   brainstorm's own last iteration; 4 additions adopted, EAV kernel pruned.
2. "Fresh instance + migrate + adjust everything + don't stop" → **staged with three safety
   rails**; production read-only; cutover is an explicit checkpoint.
3. "Corebase for other use cases" → the kernel is genuinely domain-neutral (nothing
   healthcare-specific in kernel collections); healthcare lives in typed fields/concepts,
   not a forked schema.
4. Dashboard → **Directus is the v1 dashboard** (roles/presets/insights), which is both the
   honest fast path and what the brainstorm itself recommends before custom portals.
5. The affordance/journey/policy *engines* → recorded as the v2/v3 service roadmap in
   `corebase/docs/DECISIONS.md`, to be built when availability data exists to compute over.
