# Macrocare platform evolution — design, what shipped, and your decisions

_2026-08-11. Response to the 4-part mandate (agnostic catalog, agnostic partners, naming
conventions, optimization). Grounded in a 6-reader deep audit of Directus, both mobile-app
policy surfaces, all 27 flows, the frontend, and the live sitemap._

## The governing constraint

One Directus serves three clients (macro.care, Macrocare App, Healsy). Collection names,
field names, enum values, role/channel UUIDs, and even collection-name STRINGS stored in
`bookings_catalog.collection` (221 rows) are load-bearing for apps that cannot be hot-fixed.
So the architecture is **additive evolution**: new fields, appended enum values, Studio
cosmetics, frontend registries — never renames. Everything below respects that.

## The platform already has its universal pattern

Every vertical is **definition + partner listing**:

| Vertical | Definition (what it is) | Listing (who provides it, at what price) |
|---|---|---|
| Treatments | `catalog` | `partners_catalog` (price USD) |
| Advisory | `opportunity_catalog` | `partners_opportunities` (amount_usd) |
| App services | `catalog` (kind=app_service) | `partners_catalog` — provider = the **Macrocare partner itself** |

Your clarification confirmed the third row. A future product/device vertical should reuse
this pattern, not invent a new one. Note: the `macrocare` partner currently has **zero**
partners_catalog rows — the intended model needs the team to create them (real prices).

## What shipped (all verified live or on a production-env build)

**1. Catalog agnosticism** — `catalog.kind` (treatment | app_service | subscription | meta |
product* | device*; default treatment; *reserved). Backfilled all 178 rows. The website now
filters kind=treatment in: quotation dropdown (it was offering "Chat" as a bookable
treatment), /api/catalogs, /api/search, and both sitemap emitters (with graceful retry if
the field is absent). Client-visibility no longer depends solely on the fragile
draft-category convention.

**2. Partner agnosticism** — `src/utils/partnerTypeRegistry.js`: all 14 enum values with
label/person-ness/layout/schema.org type, consumed by the 5 former hardcode sites. A
pharmacy now emits `Pharmacy` markup instead of `Hospital` + isAcceptingNewPatients (a
false claim); labs/radiology → DiagnosticLab, dental → Dentist, clinics → MedicalClinic.
`?type=` deep links accept all 14. Directus-side: type labels exist in all 9 locales now
(the App's Partners Types webhook threw for the 7 new languages), and the `centers` Arabic
label no longer says "laboratory". Adding a future type = 1 registry line + 1 label key ×9
+ 2 Directus translation rows.

**3. Naming** — Two-layer approach: API names frozen (contract), display names fixed.
Studio: editors see "Destinations (Cities)", "Leads", "Providers (Medical Network)",
"Treatment Categories" vs "Provider Specialties", with notes on every ambiguous collection.
Frontend: footer now agrees with nav ("Medical Network"); ar "Procedures" mistranslation
fixed. The canonical glossary from the 2026-07-20 UX review (provider/condition/destination/
market/corridor) is adopted as the convention for anything NEW.

**4. Optimization** — Sitemap now advertises only URLs pages actually index: partners
2,637→586, blogs 2,160→480 (~3,730 self-contradicting URLs removed; total 13,267→9,583 with
the 6,498 treatment×destination pages untouched). Plus this session's earlier work: FX
disclaimers on entity prices, localized a11y names, blog dates in 9 locales, image-delivery
fixes (1,082/1,082 published images load), lead-loss fixes, duplicate-URL 308s.

## Decisions that are yours (deliberately not actioned)

1. **App-service pricing**: create the `macrocare` partner's partners_catalog rows (real prices).
2. **Medicines/devices**: `kind` values are reserved, but a medicines listing has regulatory
   weight — explicit go/no-go needed before any UI exists.
3. **URL glossary renames** (`/diseases/` → condition URLs, categories+specialties merge):
   SEO-affecting; needs sign-off + a redirect plan. Frontend-only param renames are safe anytime.
4. **Administrator delete rights**: no content collection grants delete (archive-first
   convention). Confirm this is intended policy.
5. **Security**: rotate the static Bearer tokens embedded in the "[2] Create Countries" flow
   (dev.healsy.care, team.datac.com) and move to $env — live credentials in flow JSON. Also
   still pending: rotating the 3 secrets shared in chat earlier.
6. **Advisory taxonomy surfacing**: opportunity intent/category (6 definitions) are modeled
   and fetched but invisible — surface as /advisory filters when listings grow, or stop fetching.
7. **`features` collection** (1 row) and hidden `services` (3 drafts): populate or retire.

## Do-not-break register (from the audit; keep with the repo)

- Collections/fields/enums enumerated in Patient/Partner policies and 27 flows — additive only.
- `bookings_catalog` M2A stores collection names as strings; Partner policy filter hardcodes
  `item:partners_catalog`.
- Role UUIDs (Patient 48c36c25…, Partner 6b57b5ab…) and channel UUIDs are embedded in clients.
- Every new field on a shared collection is invisible until added to each policy's explicit
  field list; one forbidden field rejects the whole query.
- Draft status of the 8 app-service categories is load-bearing for the App/website split
  (kind now provides the robust signal, but don't publish those categories casually).
- inbox.form values are triple-coupled (Directus choices + ALLOWED_FORMS + tests).
- Sitemap is build-time: local builds bake it empty by design (APP_ENVIRONMENT).
