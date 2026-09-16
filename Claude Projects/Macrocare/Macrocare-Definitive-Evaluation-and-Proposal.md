# Evaluation of "Definitive Architecture v4.1" — and the final proposal

_2026-08-12. Evaluated against the measured state of the live platform (six-dimension audit of
Directus, both client apps' dependency surface, the website codebase, and production traffic
paths). Every claim about "today" below was measured, not assumed._

---

## 1. Verdict

**The v4.1 triad is the right destination. The spec's implied starting point and jurisdiction
are wrong, and about half its entities belong to business lines Macrocare has not entered.**

The valid move is neither "follow" nor "reinvent": it is a **staged evolution of the live
Directus toward the triad's semantics**, keeping the API contract that three production clients
depend on, and admitting spec entities only when the business line that needs them exists.

Three facts drive everything:

1. **Macrocare today is an ops-mediated marketplace, not a self-service one.** 2,036 leads,
   214 bookings, zero online payments, zero payment methods, zero insurers. The revenue loop is
   lead → operations team → WhatsApp → coordinated booking. The spec assumes checkout,
   claims, and self-scheduling — none of which exist or are prerequisites for growth today.
2. **The triad already half-exists under other names.** `partners` ≈ Provider (org+individual
   via `type`), `catalog`+`partners_catalog` ≈ MasterCatalogItem+ProviderCatalogItem (the
   master/offering split the spec mandates is ALREADY the platform's pattern, twice —
   treatments and advisory), `directus_users`+`relatives`+`bookings.requested_by` ≈
   BuyerProfile+Beneficiary (buyer≠patient is already live in the app: bookings carry both
   `user` and `requested_by`). The spec validates the existing bones; it does not replace them.
3. **The spec is written for US healthcare.** NPI (Type 1/2), DEA, CLIA, CPT/HCPCS/RxNorm,
   state-line licensure, BAAs, insurance claims. Macrocare operates in Egypt, Turkey, UAE,
   Saudi Arabia, Germany — none of these instruments exist there. The spec's own `Credential`
   entity (§7) is jurisdiction-generic and excellent; the hardcoded `billing_npi`/
   `rendering_npi` columns and the US code systems are the parts to strip.

---

## 2. What the spec gets right (adopt as the semantic north star)

| Spec concept | Status vs today | Action |
|---|---|---|
| **Providers/Catalog/Buyers triad** | Half-built under legacy names | Adopt as the naming/mental model everywhere (Studio labels already moved this way) |
| **Master vs Provider Catalog split** (§3.1/3.4) | Already the platform pattern: `catalog`→`partners_catalog`, `opportunity_catalog`→`partners_opportunities` | Formalize as THE pattern for any future vertical; enrich `partners_catalog` additively when needed |
| **Buyer ≠ Beneficiary** (§1.1, §5) | Half-live: `relatives` (38 rows, consent-free), `bookings.requested_by` | Evolve `relatives` into Beneficiary-lite (add consent fields, extend relation enum) — additive |
| **Credential entity + lifecycle** (§7, minus NPI/DEA) | **Nothing exists** — "verified partner" badges have zero structured backing | **Build.** Highest-value single new entity in the whole spec (see Phase 1) |
| **Unified Provider, kind immutable** (§4.1) | `partners.type` covers 14 kinds; frontend registry shipped this month | Follow; the `partners_doctors` junction already models affiliation |
| **Order / Appointment / Encounter separation** (§8) | `bookings` is Order+Appointment fused; `medical_records` ≈ Encounter/Report-lite | Correct target; split ONLY when payments arrive (splitting now churns two mobile apps for no capability gain) |
| **Lead with assignment + conversion** (§11.2) | `inbox` is RICHER than the spec's Lead (11 sources, UTM, locale, entity links) but has **no `assigned_to`, no link to a user account** | Adopt the two missing fields; keep ours otherwise |
| **AuditLog** (§11.9) | Directus ships `directus_activity` + `directus_revisions` natively | Already have it — do not build |
| **CostEstimate** (§11.7) | The request-quotation flow IS this, human-powered — and it is the core business loop | No new entity; the flow already wins on conversion |
| **Four-tab invariant** (§12) | Apps' concern | Endorse for Macrocare App/Healsy redesigns; irrelevant to Studio and the marketing site |

## 3. What to defer — valid design, missing business line

These are coherent in the spec but model businesses Macrocare is not in. Building them now
creates empty tables, permission surface, and operator confusion for zero revenue:

- **Coverage/insurance stack** (§6: PlanConfiguration, PlanCoverageRule, PlanNetwork,
  PlanEnrollment; §11.5 Claim; §11.6 PriorAuthorization). Today's `partners_plans` is a B2B
  listing-tier price list (4 tiers, 24 subscribed partners) — a different animal that should
  NOT be renamed into coverage. Defer the entire stack until a signed insurer/employer exists.
- **AvailabilitySlot engine, LocationResource, WaitlistEntry** (§9). No online self-booking
  exists; ops coordinates times over WhatsApp. Build when self-scheduling becomes the product.
- **Specimen, Prescription, DiagnosticReport with LOINC** (§8.3/8.6/8.7). E-prescribing and
  structured lab pipelines are regulated clinical infrastructure (and jurisdiction-specific).
  `medical_records` (patient-uploaded, 154 rows) serves the actual current need.
- **Pets/veterinary, corporate admin, gift orders** (§5, §8.1). Real option value, no demand
  signal in data. The Beneficiary-lite design below keeps the door open.
- **Payments-dependent Order state machine** (§14.1). Requires a PSP decision first
  (Paymob/Checkout/Stripe for EG/TR/AE/SA/DE) — a business decision, then a project.

## 4. Spec defects found (why "follow verbatim" is off the table)

The sign-off claims "contradiction-free". Measured against itself:

1. **Integrity rule #5 references `type = service`** — not a value in the §3.2 Catalog Types enum.
2. **Order state machine** (§14.1) uses `FULFILLING`/`COMPLETED`; the Order enum (§8.1) has
   neither (`draft, pending, confirmed, fulfilled, cancelled, refunded`).
3. **Prescription machine** (§14.6) uses `REFILL_PENDING`/`DISPENSED`/`EXPIRED`; the entity enum
   (§8.7) has none of them.
4. **Claim machine** (§14.7) emits `PARTIAL`; the Claim enum (§11.5) lacks it.
5. **Message.sender_id** (§11.3) is "buyer_profile or user_id" — a polymorphic FK with no
   discriminator column beyond sender_type; underspecified.
6. **`Community` name collision**: the live Directus already has a `communities` collection
   (org-like: website, email, members, addresses — 6 rows, referenced by `addresses` and
   `phone_numbers`, i.e., the Macrocare App uses it). The spec's plan-linked forum entity
   cannot take that name; if forums ever ship they need a new key (`plan_communities`).
7. **US-only compliance columns** (`billing_npi`, `rendering_npi`, DEA/CLIA enums) on core
   entities for a company with zero US operations.

None of these are fatal — they are exactly the class of issue that "refine" exists for.

---

## 5. The Studio question: your 8 primitives, evaluated

Your instinct is right and it names the real remaining problem: my earlier Directus work
(labels, notes, translations) polished the *names* but left the *navigation* flat — ~35 visible
collections in one scroll. Directus supports collection **groups**; the fix is pure Studio
metadata (`meta.group` + `meta.sort` + hiding junctions), zero API impact, reversible.

Your list: **Leads, Orders, Patients, Catalog, Articles, Providers, Communities, Settings.**
Verdict per item, then the refined tree:

| Your primitive | Verdict | Why |
|---|---|---|
| Leads | **Follow** | `inbox` + its junctions; the ops team's highest-traffic surface deserves the first slot |
| Orders | **Follow** | `bookings` + junctions + `medical_tourism_options` (Studio label is already "Orders") |
| Patients | **Follow, with one Directus limitation** | `relatives`, `medical_records`(+files/items), `chronic_diseases`, `phone_numbers`, `addresses`. **`directus_users` is a system collection and cannot be moved into a group** — mitigate with a saved "Patients" preset/bookmark at the top of the group |
| Catalog | **Follow** | `catalog`, `categories`, `opportunity_catalog`, `partners_plans`(+features) — all "what can be offered" definitions |
| Articles | **Follow** | `blogs`, `blogs_categories`, `featured_blog`, `testimonials` (rename group "Content" if testimonials feel odd under Articles) |
| Providers | **Follow** | `partners` + all partner junctions, `specialties` (a provider taxonomy, not a catalog one), `partners_catalog` and `partners_opportunities` (offerings live with their sellers — matches the spec's ProviderCatalogItem placement), `advisory_experts`, `features`, `keywords` |
| Communities | **Reject for now** | The spec itself absorbs communities into plans (§1.2) and no plan product exists. The existing `communities` collection is geographic/organizational — it belongs under Locations. A "Communities" nav group would be an empty promise |
| Settings | **Follow** | `preferences`, `languages`, `translations`, `channels`, `seo`, `pages_seo`, `ai_prompts`, `terms_and_conditions`, `otps` |

**Refinement: you're missing one group the data demands — Locations** (`countries`,
`governorates`, `districts`, `communities`, `landmarks`). 249+62+74+6+29 rows of geography
should not be loose. That makes the proposal **8 groups** (yours minus Communities, plus
Locations):

```
1. Leads        inbox (+ inbox_catalog, inbox_categories, inbox_medical_tourism_options — hidden)
2. Orders       bookings (+ bookings_* junctions — hidden), medical_tourism_options
3. Patients     [directus_users via pinned preset], relatives, medical_records (+ files/items),
                chronic_diseases, phone_numbers, addresses
4. Providers    partners (+ partners_* junctions — hidden), partners_catalog,
                partners_opportunities, advisory_experts, specialties, features, keywords
5. Catalog      catalog, categories, opportunity_catalog, partners_plans (+ plans_features)
6. Content      blogs, blogs_categories, featured_blog, testimonials
7. Locations    countries, governorates, districts, communities, landmarks
8. Settings     preferences, channels, languages, translations, seo, pages_seo, ai_prompts,
                terms_and_conditions, otps
```

All `*_translations` and junction tables get `meta.hidden` in the sidebar (they remain fully
editable in-context through their parent items — this alone removes ~40 entries of noise).
This is executable today in one scripted pass, and reversible the same way.

---

## 6. The final proposal — valid items, sequenced

### Phase 0 — this week, zero schema risk (execute on your nod)
1. **Studio IA reorganization** into the 8 groups above (meta only; nothing API-visible).
2. **`inbox.assigned_to`** (M2O → directus_users, nullable) + `converted_at` (timestamp) —
   the two things the spec's Lead has that ours lacks. Ops gets ownership + conversion
   tracking; per-field permissions granted in the same change.
3. **Data hygiene**: normalize `medical_records.type` legacy values (`Lab_Test`→`lab_test`,
   `Other`→`other`, 8 rows); add `college`, `neighbor`, `partner` as real `relatives.relation`
   choices (5 rows currently off-enum).
4. **Rename the geographic `communities` Studio label** ("Communities (Compounds/Orgs)") so the
   forum concept can never collide with it.

### Phase 1 — next 2–4 weeks, additive schema (the spec's best entity)
5. **`credentials` collection** — jurisdiction-generic, straight from §7 minus US columns:
   `provider` (M2O partners), `credential_type` (license/accreditation/board_cert/
   liability_insurance/other), `issuing_authority`, `credential_number`, `jurisdiction`,
   `issued_date`, `expiration_date`, `document` (file, private folder), `verification_status`
   (unverified/pending/verified/expired/revoked), `verified_at`, `verified_by`, `public`
   (bool — only number-free facts ever rendered).
   Then: the "Verified partner" badge and JCI-type claims get real, expiring, auditable
   backing; the website renders verified accreditations on partner pages (structured-data
   `hasCredential` for SEO/AEO); a nightly flow flags expiries (§7.2's cascade, sized to
   reality: flag, don't auto-suspend, while ops is the fulfillment engine).
6. **Beneficiary-lite**: add `consent_status` + `beneficiary_type` (human default) to
   `relatives`; extend the relation enum. No new collection, apps unaffected, spec-aligned.
7. **Lead→account linkage**: nullable `inbox.user` M2O set by the app/OTP flows when a lead
   belongs to a known account — closes the funnel-analytics gap (leads and users are disjoint
   datasets today).

### Phase 2 — this quarter, needs your product decisions first
8. **Multi-location providers**: new `partner_locations` collection (spec §4.4/4.5, additive;
   the current `partners.address` UNIQUE FK stays for compatibility). Unblocks hospital chains
   (Saudi German, Memorial) which today need fake "branch partner" rows — only 3 exist, all
   inconsistent.
9. **`partners_catalog` enrichment**: `status` (active/paused), `name_override`,
   `fulfillment_type` — the spec's ProviderCatalogItem fields that matter pre-payments.
   Deprecate the junk `quantity` column (91% = 1000) in the same change.
10. **Payments decision** (PSP for EG/TR/AE/SA/DE) — the gate for everything in §8/§14.1.
    Until then, "Orders" = bookings and that is correct.

### Phase 3 — explicitly parked (revisit when the business line exists)
Insurance/coverage stack; plan-linked communities; availability-slot self-booking + waitlist;
e-prescribing/specimen/LOINC pipelines; pets/corporate/gifts; Order/Appointment/Encounter
table split (do it WITH payments, in one migration, never before).

### Rejected outright
- US coding columns (NPI/DEA/CLIA/CPT/HCPCS/RxNorm) as first-class fields — keep the spec's
  `standard_codes` JSON, nullable, for the day a market needs any of them.
- Renaming live collections/fields to spec names (`partners`→`providers`, `inbox`→`leads`) —
  three clients, 221 polymorphic rows storing collection names as strings, flow scripts, and
  per-field policies all break; the two-layer naming (frozen API keys, human Studio labels)
  already delivers the readability at zero risk.
- A standalone Communities nav/entity now — the spec itself argues against it (§1.2).

---

## 7. Sign-off corrections to v4.1 (for the next revision of your doc)

Fix the five enum/state-machine mismatches (§4 above), give `Message.sender_id` a proper
polymorphic pair, rename the forum entity away from `Community`, and swap the NPI/DEA columns
for the generic `Credential` reference. With those, v4.1 becomes a clean **target** spec —
"final" as a direction, staged as an implementation.
