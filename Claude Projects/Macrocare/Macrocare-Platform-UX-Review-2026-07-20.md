# Macrocare Platform UX / Naming / Journey Review

**Date:** 2026-07-20
**Scope:** production `main` — naming & information architecture, user journeys & conversion, country-awareness UX, visual quality, and traffic-generation surfaces.
**Method:** three parallel code-grounded audits (IA, conversion, product-design) over the full `main` codebase + backend data facts; every claim cites a real file.

The production site is a solid, professional baseline. The issues below are about making it **coherent, conversion-optimized, and genuinely country-aware** — not fixing a broken site.

---

## The three cross-cutting themes

1. **One thing, many names.** The platform's core entities each go by several names, which confuses users and splits SEO signals.
2. **The funnel leaks by design.** Forms capture low-intent, hard-to-recontact leads and discard high-intent detail — which is why 51% of 1,841 leads sit "pending."
3. **"Country-aware" has no foundation yet.** There is no visitor-country axis, no currency, and Egypt-only defaults everywhere — while the data model already carries entity-location country, ready to build on.

---

## Part A — Naming & Information Architecture

### A1 (High) — The `/partners` entity has 4+ names
"Medical Network" (navbar, `Navbar.jsx:34`), "Partners" (footer, `Footer.jsx:66`), "Providers" (quote flow copy), and the homepage "All Specialties" button all point to the same `/partners` page. **Fix:** pick one public label — recommend **"Medical Network"** for navigation, **"provider"** as the unit noun, and reserve **"partner"** for the B2B/join context only.

### A2 (High) — "Treatments" is overloaded across two tiers and collides with "diseases"/"procedures"
`/treatments` actually lists **categories** (Cardiology, Oncology…); `[treatmentSlug]` is a category slug (`treatments/[treatmentSlug]/page.jsx:159`); the leaf items live at `/…/diseases/[catalogSlug]`. The same 177 catalog items are called **diseases** (URL), **treatments** (label), **procedures** (`MedicalProcedure` schema), and shaped like **conditions** (fields: `symptoms_and_causes`, `diagnosis_and_treatment`). A crawler sees `/diseases/` under a page titled "Treatments" with `MedicalProcedure` markup describing symptoms — internally contradictory. **Fix:** decide what the leaf items are (the data says **conditions**) and align URL + label + Schema.org type to one term.

### A3 (High) — Partner-funnel routes are inconsistent and cross-wired
`/join-as-partner` (marketing) vs `/request-join-partner` (the 7-step form) vs `/request-quotation` (patient form). Worse, the partner-join page's component is literally named `RequestQuotationMainPage` and imports from the `RequestQuotation/` folder (`request-join-partner/page.jsx:1,20`) — copy-paste debt that will cause the wrong form to be edited. **Fix:** nest the application at `/join-as-partner/apply`, rename the component to `PartnerApplicationForm`, move it out of the patient folder.

### A4 (Medium) — Brand name isn't canonical; the app is secretly "Healsy"
"Macrocare" / "Macro Care" / "macro.care" appear interchangeably (`llms.txt` mixes them and has a `Founded: Macrocare` data bug + "Next.js 14+" when it's 16). "Download the Macrocare app" links to a store listing titled **Healsy** (`config.js:2-3`). **Fix:** canonical wordmark **"Macrocare"**; "macro.care" is the domain only; either rename the app or disclose "the Macrocare app (Healsy)".

### A5 (Medium) — Taxonomy incoherence: categories ≈ specialties ≈ services
14 "categories" (exposed as treatments) overlap the 54 "specialties" (no browse route, but the home CTA says "All Specialties") and 3 draft "services." Dental is simultaneously a category, a specialty, and a partner type. **Fix:** collapse to **Specialty** (single browse taxonomy) → **Condition** (SEO long-tail) → **Provider** (filtered by type); retire "services" as a taxonomy term.

### A6 (Medium) — `[destinationId]` is actually a slug; en/ar parity defects
The route param `[destinationId]` filters by slug (`destinations/[destinationId]/page.jsx:216`); rename to `[destinationSlug]`. Arabic `Common.Procedures` is mistranslated as "التخصصات" (Specialties, not Procedures); duplicate keys `MedicalNetwork`/`Medical Network` and `Specialties`/`Specialities` exist.

### A7 (Medium) — No country dimension in IA
Routing is `[locale]` only. **Fix (foundational):** separate three concepts in vocabulary and structure — **market** (patient's country), **destination** (treatment city/country), **corridor** (market→destination). Keep `[locale]` for language; add country as `/[locale]/[market]/…` or a geo/cookie layer. Don't overload `[locale]` with country.

### Canonical glossary (use → not)
Company: **Macrocare** (not "Macro Care"). Provider directory: **Medical Network** (not Partners/Specialties/Providers). Directory entry: **provider** (B2B: **partner**). Clinical group: **specialty** (not category/treatment/department). The 177 items: **condition** (not disease/treatment/procedure — pick one, align URL+label+schema). Treatment city: **destination** (backend: governorate). Patient country: **market**. Market→destination: **corridor**.

---

## Part B — User Journeys & Conversion

### The structural cause of the 51%-pending funnel
Seven form types dump into one `inbox`. The two highest-traffic entry points (hero form, global contact form on every page) capture **name + phone only, no email** (`RequestQuotationForm.jsx:47-55`, `Contact.jsx`), and the rich 6-step quotation only writes to the DB on the **final** step (`RequestQuotationMainPage.jsx:112-141`) — so abandoned high-intent leads (destination, treatment, files) are discarded while phone-only low-intent leads pile up unreachable. There is **no automated patient confirmation** — the success screen just says "quote in 5 minutes, download the app" (`Complete.jsx`).

### Top 10 conversion improvements (ranked)
1. **(High) Fix the hero "Book Free Consultation" CTA** — the most prominent CTA on the site opens a promo video, not a booking (`HeroSection.jsx:56-62`, `HowWeWork.jsx:8-10`).
2. **(High) Fire an automated confirmation + human-SLA on every lead** (email/WhatsApp, reference #, "manager contacts you within X hrs") — directly attacks the pending-lead problem.
3. **(High) Collapse the 6-step form** to ~2 phases; make destination/provider/nationality/travel-prefs optional and post-consultation. Front-loading logistics before a diagnosis is the core drop-off driver (`DestinationStep.jsx:56`, `TravelPreferencesStep.jsx:73`).
4. **(High) Persist partial form data per step** so high-intent abandoners aren't lost.
5. **(High) Add a patient-facing primary CTA to the navbar** — today the only nav button is "Join as Partner" (`Navbar.jsx:91`), i.e. it targets supply, not the demand that drives revenue.
6. **(High) One primary CTA per page** — standardize on the light `BookNow` modal for patients; the doctor page currently shows two competing CTAs (`Doctor.jsx:47,113`), and the mobile sticky bar overlaps the WhatsApp button (`Doctor.jsx:169` vs `FloatedWhatsapp.jsx:44`).
7. **(High) Capture email in the hero and global contact forms** — two biggest lead buckets are phone-only, un-nurturable.
8. **(High) Make the journey country-aware** — geo-default the phone country, currency, destinations, and WhatsApp. Today `CountryCodeInput.jsx:164` hardcodes +20 Egypt for every visitor worldwide.
9. **(High) Replace fabricated trust signals** — testimonials always render 5 stars + "Verified from Google" even on static fallbacks (`Testimonials.jsx:61-83`); provider cards hardcode 5.0 (`PartnerCard.jsx:53`). Add real, dated, attributed reviews, accreditation/verification badges, a named medical reviewer, and a data-security line at medical-data entry. Surface "same price, no hidden fees" at the quote step.
10. **(High) Cut partner-signup friction** — ~20 required fields incl. bilingual copy + website + two OTPs; move to express-interest-first with the rest in a dashboard.

**Ship-this-week quick wins:** #1, #5, star/badge removal in #9, the WhatsApp/sticky overlap in #6, and remove the PII `console.log` in `inbox/route.js:34`.

---

## Part C — Country-Awareness, Visual Quality & Traffic

### C1 — Country-awareness (target state)
The data model already carries entity-location country (destinations, partners, and testimonials all expose `country.flag`/`country.translations.name`). What's missing is the **visitor** axis. Priorities:
- **(High) No detection/routing** — `proxy.js` only prefixes locale and forces `/`→`/en`. Adopt `/[country]/[locale]` with edge GeoIP + cookie override (server-side, not the flawed client-side approach of the `country-aware` branch).
- **(High) Contact channel is Egypt-only and inconsistent** — WhatsApp hardcoded `+201066042282` in 4 places, and the footer uses a *different* number `+201055680098` (`Footer.jsx:83`). Introduce a `country_configs` collection (`whatsapp/phone/currency/hours` per market); fix the number mismatch now regardless.
- **(High) No currency or consumer price surface** — see the new Top Treatments section (below) for the first "from {currency}" surface; extend the pattern.
- **(Medium) Same-country trust unused** — testimonials carry country but are fetched globally; prioritize same-country first.
- **(Medium) Prioritization is a static `is_featured` flag** — move to country-weighted `priority_score` sorted server-side.
- **(Medium) hreflang is language-only** — needs country-qualified alternates (`ar-sa`, `en-sa`…) + sitemap fan-out for the country model.

**Switcher spec — three distinct axes (do not conflate):** Country (market) sets currency default, prioritization, local contact, and path; Language (`ar`/`en`/+de/tr) is independent; Currency defaults from country but is independently overridable. One navbar control → popover with three labeled selects; mirror in the footer; build RTL-first with logical properties.

### C2 — Visual quality & modernity
- **(High) The design system has two conflicting sources and the JS config is dead.** This is Tailwind v4 (source of truth = `@theme` in `globals.css`); there is **no `@config` directive**, so `tailwind.config.js` never loads — its colors, fontSizes, radii, screens, and *all animations* are dead. **Delete it; make `@theme` the single source.**
- **(High) Widely-used color shades don't exist → silent unstyled UI.** `secondary`/`success`/`warning`/`error` ship only a few shades, so the **danger button has no background** (`Button.jsx:28`), several badges render unstyled, and decorative elements are invisible. Ship complete 50–950 ramps.
- **(High) Primary CTA fails contrast** — the scale is inverted (`primary-600=#60a5fa` lighter than `primary-700`), giving ~2.5:1 white-on-blue, below WCAG AA, on the primary button sitewide. Re-map to darker AA-passing blues.
- **(High) Brand fonts declared but never loaded** — Inter/Plus Jakarta Sans have no `next/font`/`@font-face`; the Arabic `@font-face` has a **typo (`'Rubic'`)** with a serif fallback. Load the fonts; fix the typo.
- **(High) Untranslated English hardcoded** on the bilingual site (`ContactComplete.jsx:46,89`).
- **(Medium) RTL correctness** — ~125 physical direction classes vs ~14 logical; shared Button/Input/Select and CMS content bake in `ml/mr/left/right`; `ContactComplete.jsx:16` has a `isRTL ? ArrowRight : ArrowRight` bug that never flips. Standardize on logical properties (`ms/me/ps/pe/start/end`).
- **(Medium) Polish/trust** — emoji used as UI icons, the "TikTok" footer icon is actually a music-note glyph, fake 5.0 ratings, leftover `console.log`s.
- **(Medium) Imagery weight** — 589 KB PNG hero LCP, 347 KB non-designed OG image, 13 raw `<img>`, render-blocking Material Symbols stylesheet with zero usages.

### C3 — Traffic generation (SEO landing surfaces)
The metadata engine (`utils/Seo.js`) is genuinely good (self-canonical, hreflang, OG, AR-duplicate handling). The gaps are in templates and content:
- **(High) Missing `<h1>`** on disease/catalog detail, destination detail, and blog list; home `<h1>` is `sr-only` "Macrocare"; partners list has two generic `<h1>`s.
- **(High) Generic `Macrocare | Macrocare` titles** when a CMS `seo` record is absent (`Seo.js:344`) — this hits exactly the backend gap (54 specialties, 21 treatments, 11 destinations). Add a **templated per-entity fallback** (`"{name} | Macrocare"` + a real description) to recover hundreds of unique titles with no backend work.
- **(High) Treatments & partners list pages are client-only** — links and pagination aren't in server HTML, throttling crawl discovery to the money pages. Server-render them (destinations/blog already do — copy that pattern).
- **(High) Destination detail 404s for non-featured destinations** (`destinations/[destinationId]/page.jsx:216,67`) — use `is_featured` for ordering, not existence.
- **(Medium) The E-E-A-T kit is built but dead** — `src/Components/SEO/*` (AISummary, PageFAQ, MedicalDisclaimer, MedicalReviewBadge) is imported nowhere; FAQ schema only on `/faq`. Wire reviewer bylines, disclaimers, and per-page FAQ schema into medical templates.
- **(Medium) Faked freshness** — `lastReviewed`/`dateModified` set to build-time "today"; use real content timestamps.

---

## Recommended fix-first ordering

1. **SEO quick wins, no backend needed:** templated per-entity title/description fallback; add missing `<h1>`s; server-render treatments & partners lists; stop 404-ing non-featured destinations. Grows and converts organic traffic on surfaces you already have.
2. **Design-system truth + accessibility:** delete `tailwind.config.js`, complete the `@theme` color ramps, fix the inverted primary scale (contrast), load Inter/Plus Jakarta + fix `Rubik`, port animations. High visible-quality/a11y payoff.
3. **Naming coherence:** the three renames (collapse categories+specialties → **specialty**; one term for the 177 items → **condition**, aligned URL+label+schema; one name for `/partners` → **Medical Network** + **provider**).
4. **Conversion structure:** auto-confirmation + SLA on leads; shorten the 6-step form + persist per step; capture email; patient CTA in navbar; one primary CTA per page; real trust signals.
5. **Country foundation:** `country_configs` + localized contact + same-country testimonials → then `/[country]/[locale]` routing, `priority_score` engine, currency, country-qualified hreflang. (The new Top Treatments section is the first working piece of this.)
