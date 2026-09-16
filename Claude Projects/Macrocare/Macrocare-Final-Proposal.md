# Macrocare — The Final Proposal

_2026-08-12. This document consolidates and supersedes the working papers produced across the
whole engagement: the platform assessment and UX/naming review (2026-07-20), the 71-finding
adversarial review (rounds 1–5, REVIEW-FINDINGS.md), the six-dimension platform audit, the
platform-evolution design, the CMS content issues log, and the evaluation of the
"Definitive Architecture v4.1" spec (Macrocare-Definitive-Evaluation-and-Proposal.md).
Everything in §1 is measured and already live; everything in §4+ is proposed._

---

## 1. Baseline: what Macrocare is and where it stands

**The business today** is an operations-mediated medical marketplace: visitors and app users
generate leads (2,036 in `inbox`, 11 capture surfaces), the operations team converts them over
WhatsApp/phone into coordinated bookings (214), fulfilled by a network of 349 providers across
Egypt, Turkey, UAE, Saudi Arabia and Germany. There are **no online payments, no insurers, no
self-scheduling** — the human loop is the product, and it converts.

**One Directus serves three clients** (macro.care website, Macrocare App, Healsy), which is why
every schema rule in this proposal is additive-only: collection keys, field names, enum values
and four collection names stored as string literals in booking rows are load-bearing beyond
the website's reach.

**State after this engagement — shipped and verified on production:**

- **Data model**: `catalog.kind` discriminator (treatment / app_service / subscription / meta,
  + reserved product / device) created, backfilled across all 178 rows, and enforced at every
  website read — the quote form no longer offers "Chat" as a bookable treatment. The
  master/offering pattern (`catalog`→`partners_catalog`) confirmed as THE platform pattern,
  already instantiated twice (treatments, advisory).
- **Provider agnosticism**: a single 14-type registry drives labels, person/org layout,
  deep-links and schema.org markup. Pharmacies are `Pharmacy`, labs are `DiagnosticLab`,
  doctors are `Physician` — previously everything non-doctor was marked up as a Hospital
  accepting new patients. App dropdown labels now exist in all 9 locales (was en/ar only —
  the Partners-Types webhook threw for the other 7).
- **A third browse vertical**: /specialties + 54 detail pages, launched entirely from data that
  was already complete (9-locale translations, images, 2,906 provider links) — with SEO,
  AEO summaries, sitemap and directory deep-links.
- **Index honesty**: sitemap rebuilt to 9,863 URLs from 13,267 — every URL removed was one the
  page itself noindexed (partners/blogs/destinations now advertise only genuinely-translated
  locales; app services excluded). First partially-translated specialty was handled correctly
  automatically.
- **Trust & correctness sweep**: fabricated advisory contact details removed (single source
  `utils/contact.js`), lead-loss bugs fixed (double-submit, cross-submitter email reuse,
  100-row dropdown cap, mid-typing overwrites, silently-discarded rate-limited leads),
  API input validation, keyboard accessibility, RTL fixes, FX disclaimers on all price
  surfaces, localized dates/numbers in all locales, 1,082/1,082 published images loading
  (three separate root causes fixed: folder-scoped permissions, oversized source, AVIF).
- **Studio naming layer**: editors see "Destinations (Cities)", "Leads", "Providers (Medical
  Network)" etc. with explanatory notes; API keys untouched. Administrator role has correct,
  deduplicated grants; sitemap-killing per-field denials fixed at the source.
- **Gates**: 174 tests + build + boot-and-probe smoke in CI; the smoke gate exists because a
  green build once shipped a sitewide 500.

**Known fragilities (unchanged, documented):** main auto-deploys with no staging; the
GitHub→EasyPanel webhook is unreliable (two incidents this engagement — one needed a manual
deploy click); production Node is pinned by nixpacks to 22.11 (jsdom override compensates).

---

## 2. Architecture direction: the v4.1 triad, staged

The v4.1 spec's **Providers / Catalog / Buyers** triad with Buyer≠Beneficiary is adopted as the
platform's semantic north star — with the corrections from the evaluation:

- **The triad half-exists already**; evolution, not rebuild. `partners` ≈ Provider,
  `catalog`+`partners_catalog` ≈ Master/Offering, `directus_users`+`relatives`+
  `bookings.requested_by` ≈ Buyer/Beneficiary.
- **Jurisdiction-correct**: the spec's generic `Credential` entity in; NPI/DEA/CLIA/CPT
  columns out (kept only as an optional `standard_codes` JSON for a future market).
- **Business-line gating**: insurance/claims/prior-auth, self-scheduling slots/waitlists,
  e-prescribing/specimen pipelines, pets/corporate/gifts are deferred until the line exists —
  they are coherent designs for businesses Macrocare is not yet in.
- **Payments is the hinge**: the Order/Appointment/Encounter table split happens WITH the PSP
  integration, in one migration, never before (it would churn two mobile apps for zero
  capability today).
- The spec's five internal enum/state-machine mismatches and the `Community` name collision
  with the live geographic `communities` collection are corrected in any adopted version.

**Naming system (final):** two layers. Layer 1 — API keys and enum values are frozen forever
(three clients). Layer 2 — every human surface uses the canonical glossary: *Medical Network*
(directory) / *provider* (unit) / *partner* (B2B), *specialty*, *treatment*, *destination*,
*market* (patient origin), *lead*, *order*. Studio labels, nav/footer, and schema.org already
comply. URL segments (`/diseases/`, `[treatmentSlug]`) are Layer-1-adjacent: renaming is
deferred until a planned redirect project (D4) — 13k indexed URLs move only with a 301 map and
a traffic window.

---

## 3. Studio information architecture (answers the 8-primitives directive)

Eight groups, pure Studio metadata (`meta.group`/`meta.sort`/hide junctions), zero API impact,
reversible in one pass. Your original eight, minus Communities (the spec itself absorbs
communities into plans that don't exist; the existing `communities` collection is geography
and moves to Locations), plus **Locations**:

| # | Group | Collections |
|---|---|---|
| 1 | **Leads** | inbox (junctions hidden) |
| 2 | **Orders** | bookings (junctions hidden), medical_tourism_options |
| 3 | **Patients** | relatives, medical_records (+files/items), chronic_diseases, phone_numbers, addresses — `directus_users` pinned via preset (system collection, cannot be grouped) |
| 4 | **Providers** | partners (junctions hidden), partners_catalog, partners_opportunities, advisory_experts, specialties, features, keywords |
| 5 | **Catalog** | catalog, categories, opportunity_catalog, partners_plans (+features) |
| 6 | **Content** | blogs, blogs_categories, featured_blog, testimonials |
| 7 | **Locations** | countries, governorates, districts, communities, landmarks |
| 8 | **Settings** | preferences, channels, languages, translations, seo, pages_seo, ai_prompts, terms_and_conditions, otps |

~40 junction/translation tables disappear from the sidebar (still editable in-context).

---

## 4. Roadmap

### Phase 0 — this week (my execution, on your approval; zero schema risk)
| Item | What it does |
|---|---|
| Studio IA reorganization | The 8 groups above |
| `inbox.assigned_to` + `inbox.converted_at` | Lead ownership + conversion timestamps — the only two things v4.1's Lead has that `inbox` lacks (permissions granted in the same change) |
| Data hygiene | Normalize 8 legacy `medical_records.type` values; legalize 5 off-enum `relatives.relation` values; relabel geographic `communities` in Studio |

### Phase 1 — 2–4 weeks (additive schema + content; highest new value)
| Item | What it does |
|---|---|
| **`credentials` collection** | Jurisdiction-generic (§7 of v4.1 minus US columns): type, authority, number, jurisdiction, dates, private document, verification lifecycle. Gives "Verified partner" and accreditation claims real, expiring, auditable backing — today they have none. Website renders verified accreditations + `hasCredential` structured data; nightly flow flags expiries (flag, not auto-suspend, while ops mediates fulfillment) |
| Beneficiary-lite | `consent_status` + `beneficiary_type` on `relatives`; relation enum extended. Formalizes Buyer≠Beneficiary without new collections; apps unaffected |
| Lead→account linkage | Nullable `inbox.user` M2O, set where the app/OTP flow knows the account. Today leads and user accounts are fully disjoint datasets — no funnel analytics can exist |
| Content: specialty SEO records (54) and app-service pricing | Team tasks — see §6 |

### Phase 2 — this quarter (each gated on a §5 decision)
| Item | Gate |
|---|---|
| Multi-location providers (`partner_locations`, additive; `partners.address` stays) — unblocks hospital chains that today fake branches (3 inconsistent rows) | D-effort only |
| `partners_catalog` enrichment: `status`, `name_override`, `fulfillment_type`; deprecate junk `quantity` (91% = 1000) | Coordinated Partner-policy update |
| Payments integration → then the Order/Appointment/Encounter split | **D1** |
| Staging service + deploy-webhook repair; `NIXPACKS_NODE_VERSION` bump, drop jsdom override | **D6** |
| Per-country WhatsApp lines | Verified numbers exist (**D2-adjacent**) |

### Phase 3 — parked until the business line exists
Insurance/coverage stack (PlanConfiguration→Claims); plan-linked communities; self-scheduling
(AvailabilitySlot/WaitlistEntry/LocationResource); e-prescribing/specimen/LOINC; pets,
corporate admin, gift orders.

### Rejected (standing decisions)
Renaming live collections/fields to spec names; US coding columns as first-class fields;
standalone Communities section; any fabricated data — metrics, ratings, contact details,
stock portraits — under every future feature (this rule caught real incidents twice).

---

## 5. Decisions required from you (with recommendations)

| # | Decision | My recommendation |
|---|---|---|
| D1 | **Payments PSP** for EG/TR/AE/SA/DE | Evaluate Paymob (EG-first) + Stripe (DE/international) this quarter; decide before any Order-model work |
| D2 | **App-service pricing**: populate `partners_catalog` rows for the `macrocare` partner (18 services) | Yes — ops enters real prices; makes your "Macrocare is a provider like any other" model true in data |
| D3 | **Medicines/devices verticals** | Defer; `kind` values reserved. Regulatory review before any UI exists |
| D4 | **URL renames** (`/diseases/` → glossary-aligned) | Defer to a dedicated redirect project; never piecemeal |
| D5 | **Delete permissions** | Keep archive-only convention platform-wide; document it as policy (status quo, now explicit) |
| D6 | **Staging + deploy reliability** | Approve a small staging service on production-identical infra + fix/replace the GitHub→EasyPanel webhook; the manual-deploy incident shows the gap |
| D7 | **Partner/blog translation expansion** beyond en/ar | Either fund translation waves (sitemap auto-expands per row — the machinery now handles partial coverage correctly) or accept en/ar as deliberate; both are now honest |
| D8 | **Provider reviews go-live** | `testimonials.partner` + `rating` are wired end-to-end and render when populated; needs only an editorial process for genuine reviews |

## 6. Team tasks (content/ops — no code needed)

1. Author the 54 specialty SEO records (relation exists; fallback templates serve meanwhile).
2. Enter real app-service prices under the `macrocare` partner (D2).
3. Remaining editorial items in CMS-CONTENT-ISSUES.md (the mechanical defects are fixed; the
   judgment calls are listed there).
4. Review the six draft "app-service" categories: they stay draft deliberately (App-only);
   `kind` now guards the website regardless.
5. Advisory listing photos for the 4 draft opportunities before publishing them.

## 7. Security actions (rotate now)

1. **Neo4j Aura** instance `7e93ec88` ("Shining") password — exposed into this session's
   transcript via an open TextEdit document during a file-access attempt.
2. **Static bearer tokens** for `dev.healsy.care` and `team.datac.com` embedded in the
   Directus flow "[2] Create Countries" — move to `$env` and rotate.
3. The **Directus admin token and EasyPanel token** shared in chat earlier in the engagement —
   rotate both (standing item; the local env files at `~/.macrocare-directus.env` /
   `~/.macrocare-easypanel.env` then get the new values).

## 8. Operating norms (how all of the above ships)

Additive-only on the shared backend; per-field permission grant verified with every new field
(one forbidden field rejects whole queries — this caused four incidents); build + 174 tests +
smoke before every push; production verification after every deploy (watchers, not hope);
no fabricated data ever; decisions with revenue, regulatory or URL impact land in §5, not in
code first.

---

*Supersedes as the single planning document. Detailed rationale: v4.1 evaluation in
Macrocare-Definitive-Evaluation-and-Proposal.md; naming glossary in
Macrocare-Platform-UX-Review-2026-07-20.md Part A; measured audit facts reproducible from
Directus at any time.*
