# Refined Spec — Country-Aware "Top Treatments" Homepage Section

**Status:** Validated against live Directus data 2026-07-20. Awaiting two decisions (currency, relevance source) before build.
**Replaces:** the 3-card "How Macrocare Works" block on the homepage (the red-boxed section).

> Note on placement: "How It Works" is a genuine conversion aid on a medical-tourism site (it reduces perceived risk). Recommend **not deleting it** — move it lower and insert the Top Treatments section above it, or make Top Treatments the replacement and relocate How-It-Works into a slim strip. Final call is yours.

---

## 1. Data reality (what the logic can actually stand on)

| Need | Source | Status |
|---|---|---|
| "Start From" price | `partners_catalog.price` (float) | ✅ 1,917/1,922 rows; 122/165 treatments have ≥1 priced partner |
| Which destinations offer a treatment | `partners_catalog` → `partners.address.governorate` → `.country` | ✅ 271/272 partners resolve |
| Editorial ordering | `catalog.sort`, `governorates.is_featured` | ✅ present |
| Treatment relevance **per visitor country** | `catalog_countries` (proposed) OR lead history | ❌ junction doesn't exist; `country_of_residence` only 18/1841 |
| Destination preference **per visitor country** | `governorates_countries` (proposed) | ❌ doesn't exist |
| Currency / localized price | (none) | ❌ no currency field; prices appear to be EGP |

---

## 2. The ranking logic (define once, drive from data)

For a resolved visitor country `C` (from the existing detection chain), render the top **N=6** treatments:

**Step 1 — Candidate treatments (relevance):**
- If `catalog_countries` exists → order by `priority_score DESC` for country `C`.
- Else (today) → use a **curated relevance map** (config or a new lightweight CMS field), falling back to global `catalog.sort` and category coverage. Never show a treatment with zero priced partners.

**Step 2 — Best destination(s) per treatment for `C`:**
- If `governorates_countries` exists → highest `priority_score` destination for `C` that has a priced partner offering the treatment.
- Else → prefer `is_featured` destinations, tie-broken by (a) lowest price and (b) partner count offering it. (This is the honest "best destination" today: where it's actually available + cheapest + most-supplied.)

**Step 3 — Best partner in that destination:**
- Among partners in the chosen destination offering the treatment, pick by lowest `partners_catalog.price` (later: factor partner plan tier / rating when that data exists).

**Step 4 — "Start From" price:**
- `Start From = MIN(partners_catalog.price)` across the eligible partner set for `(treatment, destination(s) shown)`.
- Display rules are gated on the **currency decision** (see §4).

**Step 5 — CTAs:**
- Each treatment badge → treatment detail page (`/treatments/[slug]` or the disease route already in the app).
- Section-level primary CTA → full catalog (`/treatments`), labeled per locale.

---

## 3. Rendering / correctness requirements (avoid the current branch's mistakes)

- **Compute server-side.** Do the min-price aggregation in a server component / route (Directus `aggregate` + `groupBy`), not in a client effect — no post-hydration text swaps, no layout shift, indexable content.
- **Real data only.** No hardcoded ratings, no invented "savings %", no placeholder partners. If a value isn't in the data, don't show it.
- **Empty-state safe.** If `C` has thin coverage, fall back to global top treatments rather than an empty grid.
- **i18n.** All labels via translation keys (en/ar), prices via `Intl.NumberFormat` with the correct locale + currency; RTL-correct.
- **Cache.** `unstable_cache` keyed by **country + locale** so markets don't cross-contaminate.
- **Images** via `next/image`/`OptimizedImage`, from Directus assets — not Unsplash.

---

## 4. Confirmed decisions (2026-07-20)

**Currency model (confirmed):** Partners quote in whatever currency they accept → converted to **Macrocare's base currency** → displayed to the visitor in **their origin-country currency**, unless the visitor switches currency manually. FX is two-hop: `partner_currency → base_currency → origin_currency`.

Data implications (none of this exists yet):
- `partners_catalog.currency` — the partner's quoting currency (new field; backfill needed).
- Base-currency setting for Macrocare (config/Settings).
- FX rate source (base ↔ all supported currencies), refreshed on a cadence.
- `country → currency` map (origin currency per visitor country).
- A currency switcher UI + persisted preference (cookie/localStorage), independent of language.

**Relevance source (confirmed): both, phased.** Ship a curated country→treatments/destinations map now, AND stand up the data layer (`catalog_countries` / `governorates_countries` with `priority_score`) + start capturing `country_of_residence` and treatment interest on the lead forms in parallel; switch the section to data-driven once signal accrues.

**Sequencing (confirmed): both tracks in parallel** — platform-wide UX/naming/journey review runs alongside this feature build. Feature is built on a branch off `main` (never `main` directly — it auto-deploys).

---

## 5. Phased build plan

**Phase 1 — ship now (real data, honest, no fabrication):**
- Server-side section: top N=6 treatments for the resolved country via the **curated relevance map**, each with best destination(s) + best partner resolved from real `partners_catalog` + address→governorate→country data.
- `Start From = MIN(partners_catalog.price)` for the eligible set. **Interim currency assumption:** existing prices are treated as **base currency**; displayed converted **base → visitor currency** via an FX table, with a **currency switcher** and an "indicative, confirmed on quotation" note. Real MIN prices; no partner-currency hop yet.
- CTAs: each badge → treatment detail; section CTA → `/treatments`. Full i18n (en/ar), RTL-correct, `next/image`, country+locale cache key.

**Phase 2 — data-driven + full FX:**
- Add `partners_catalog.currency`, base-currency config, live FX source → complete the `partner_ccy → base → origin` pipeline and backfill.
- Add `catalog_countries` / `governorates_countries` junctions; begin capturing visitor country + treatment interest on forms; switch relevance + destination priority to data-driven.
