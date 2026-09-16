# Macrocare Platform Assessment

**Date:** 2026-07-20
**Scope:** Company & platform understanding, live Directus backend (`dashboard.macro.care`), frontend repo `macrocare-next` (`country-aware` branch proposed for merge to `main`), and the production site (`macro.care`).
**Method:** Live backend data audit via Directus API; three independent code reviews of the branch (correctness/architecture, security, SEO/i18n/performance) with the two server-side crashes reproduced against the live backend; production site inspection (EN + AR).

---

## 1. What Macrocare Is

Macrocare ("Navigating Health Journeys Beyond Boundaries", macro.care) is a **medical-tourism marketplace** that manages a patient's full journey — quotation → consultation → treatment plan → travel logistics (flights, accommodation, airport pickup, translator, companion) → coordination with providers through a dedicated account manager. Its promise is transparent pricing ("same price whether you pay us or the provider, no hidden fees").

**Business shape (from live data):**
- **Supply:** ~330 partners — 220 doctors, 78 hospitals, plus laboratories, radiology centers, dental centers, pharmacies, home-care providers. 272 are published.
- **Destinations:** Egypt is the hub (Cairo, Alexandria, Giza, Sharm El-Sheikh, Luxor…), plus Turkey (Istanbul, Izmir, Ankara…), UAE (Dubai, Ajman, Sharjah), Saudi Arabia (Jeddah, Riyadh, Madina, Aseer), and Germany (Hamburg). 23 destination cities published.
- **Catalog:** 177 treatments/procedures across 14 published categories (Cardiology, Oncology, Dental, Fertility, Orthopedics, Cosmetic, Mental Health & Addiction, Homecare…), plus 54 medical specialties.
- **Demand:** 1,841 leads in `inbox` and 196 `bookings`. Target patient markets are Egypt + GCC + Jordan/Iraq + Turkey + Germany (Arabic-first audience).
- **Channels:** one Directus backend serves the macro.care website, the Macrocare App, and the Healsy app; plus insurance/affiliate "communities" (MyCareEver, Asas, AQA).
- **Content:** bilingual English (en-US, LTR) / Arabic (ar-SA, RTL). Translation coverage is excellent (~100% on published catalog, partners, blogs, specialties).

**Strategic direction:** a "country-awareness" initiative — detect the visitor's country and re-prioritize destinations, treatments, testimonials, and articles per market (e.g. Saudi visitors see Cairo/Alexandria first; UAE visitors see Giza first), with localized currency and WhatsApp routing. The `country-aware` branch is the first implementation attempt.

---

## 2. Headline Verdict: Do **Not** Merge `country-aware` to `main` Yet

`main` auto-deploys to production with no staging gate. The `country-aware` branch (226 files, ~59k insertions) is **not merge-ready**. All three independent reviews reached the same conclusion. The branch would, on merge:

- **Crash two page types in production** (verified server-side), and
- **Damage SEO site-wide** (title rewriting + 16 empty locales), and
- **Ship fabricated medical trust signals** (fake ratings, fake partner hospitals, fake "AI"), and
- **Break the primary conversion CTA** for every non-Egyptian visitor (placeholder WhatsApp numbers).

It also **does not actually implement** the country-aware architecture its own 23-document spec (`docs/`) defines — there is no `/[country]/[locale]` routing, no edge/GeoIP middleware, and none of the proposed Directus junction collections exist. The shipped feature is client-side cosmetic personalization over hardcoded data.

The branch's own architecture review (`docs/review/macrocare-architecture-review-report.md`) rated the plan "Conditional Go" at 6.4/10 with 4 unresolved blockers. The implementation has not cleared them and has added new defects.

---

## 3. Prioritized Findings

### P0 — Blockers (must fix before any merge / immediate action)

| # | Finding | Location | Consequence |
|---|---------|----------|-------------|
| 1 | **Hospital/facility partner pages crash** — `useTranslations` used but never imported | `Hospital.jsx:12` | Every hospital partner detail page renders the error fallback. Verified at runtime. |
| 2 | **Blog sidebar crashes** — same missing import | `AppComponent.jsx:8` | `/blog` throws server-side; sidebar replaced by error boundary on every blog page. Verified. |
| 3 | **Placeholder WhatsApp numbers** — 10 of 11 country numbers are fake (`966500000000`, etc.); only Egypt is real | `FloatedWhatsapp.jsx:27-38` | The site's main conversion CTA opens a chat to a nonexistent number for any SA/AE/KW/QA/OM/BH/JO/IQ/TR/DE visitor. |
| 4 | **Leaked Directus token in git** | `next.config.mjs:3-5`; history | **Confirmed revoked server-side (returns 401)** — live exploit closed. Still must be purged from git history. |
| 5 | **Fabricated medical trust signals** — fake ratings ("4.8", "215 reviews"), fake partner hospitals (Acibadem/Bumrungrad/Apollo), invented savings ("E-visa 55% savings"), non-functional "AI Care Navigator" | `Home.jsx:86-152,317-338`; `CareNavigator.jsx` | On a YMYL medical site this is an E-E-A-T and possibly regulatory/consumer-protection problem, not cosmetic. |
| 6 | **16 new empty locales are routable + indexable** (`/ru`, `/fr`, `/zh`…) with no translations, non-existent CMS language codes, hreflang listing only en/ar | `routing.js`, `request.js`, `config.js`, `Seo.js:393` | ~16× duplicate/thin indexable copies of every URL; crawl-budget waste; served in the language switcher to users who then get English UI over empty content. |
| 7 | **Client-side title rewriting** appends the visitor's detected country to `document.title` on every page | `CountryContext.js:150-208` | Googlebot (US IP, no cookies) defaults to Egypt → every indexed title gets "Macrocare Egypt" appended, diverging from server HTML/OG/schema (cloaking-adjacent); also rewrites factually correct titles ("Hospitals in Turkey" → "…Saudi Arabia") and flickers on navigation. |
| 8 | **Deleted Tailwind theme vars still in use** — `--breakpoint-tablet`, `--text-30/19/25`, etc. removed but referenced in ~28 places | `globals.css` + careers/partner-join pages | In Tailwind v4 the `tablet:` variants and text utilities silently vanish → broken responsive layout on careers pages and the partner-join form. |

### P1 — High (fix before relying on the feature / near-term hardening)

| # | Finding | Location | Consequence |
|---|---------|----------|-------------|
| 9 | **Unauthenticated file-upload proxy** using the privileged server token; no auth, no type/size validation, no rate limit | `api/files/route.js:15-30` | Anyone can upload arbitrary files into Directus assets served from `macro.care` (malware/phishing hosting, storage/cost abuse). |
| 10 | **No rate limiting on public POST endpoints** — OTP, inbox, partner-signup, files | `send-otp`, `verify-otp`, `inbox`, `join-partner` routes | SMS/email bombing (direct cost), OTP brute-force, unlimited CRM lead-spam. |
| 11 | **Client-controlled `fields`/`filter` passed straight to Directus** with the server token | ~10 API routes; worst: `blog/route.js:68-75` | Over-fetching via relational traversal/wildcards and arbitrary filtering/enumeration, bounded only by token scope. |
| 12 | **Dark mode auto-enables site-wide** via `prefers-color-scheme`, implemented as blanket `!important` inversions on pages never designed for dark | `layout.js:87-98`, `globals.css` | High risk of unreadable regions (custom selects, photo overlays, brand-hex components) across the whole legacy site. |
| 13 | **Architecture divergence** — client-only detection with a hardcoded 11-country array and a `macrocare_country` cookie no server code reads; none of the documented `/[country]/[locale]`, middleware, or junction collections exist | `CountryContext.js`; `src/` | The country-personalization investment is invisible to search engines, uncacheable per country, and the documented migration path is untouched. |
| 14 | **Homepage is a 906-line client component** + new `framer-motion` dep + opacity-0 SSR sections + Unsplash-hosted LCP image | `Home.jsx`, `AnimatedSection.jsx:46`, `Home.jsx:195` | Content invisible pre-hydration/in HTML snapshots; larger bundle; LCP/INP regression on the most important SEO page; third-party CDN dependency for a medical brand's hero. |

### P2 — Medium (quality, correctness, hygiene)

- **Mass-assignment on inbox** — raw request body forwarded unmodified to `/items/inbox`; caller can set any token-writable field (`inbox/route.js:24,51`).
- **JSON-LD XSS** — CMS blog titles flow unescaped into `dangerouslySetInnerHTML` JSON-LD; `</script>` in a title breaks out and executes (`StructuredData.jsx:16`, `Seo.js:282`). HTML body is correctly DOMPurify-sanitized; structured data is not.
- **Patient PII logged** — `console.log(bodyText)` writes full lead payload (name, phone, medical message) to stdout on every submission (`inbox/route.js:34`).
- **Thin CSP + no HSTS** — only `frame-ancestors` is set; no `script-src`/`default-src` (so #JSON-LD XSS runs unrestricted), no HSTS (`next.config.mjs`).
- **Open image-optimization proxy** — `remotePatterns` hostname `**` + `dangerouslyAllowSVG` → `/_next/image` fetches from any host (SSRF-lite, bandwidth abuse).
- **Root layout locale bug** — reads `params.locale` above the `[locale]` segment (always undefined); `/ar` renders `<html lang="en">` — wrong language declaration for all Arabic pages.
- **Direction from translation strings** — `dir={t("ltr")}`; a missing/drifted key renders a literal string as the `dir` attribute; `ur` (RTL) falls back to English → `dir="ltr"` while Navbar treats it as RTL.
- **Internal error leakage** — 15 routes return raw Directus error bodies (`details: errorBody`), exposing collection/field names.
- **Dead code at scale** — ~2,500+ lines of unmounted Home components (`PersonalizationBanner`, `HeroSection`, `MarketStats`…) plus the demo `hasActiveMission` toggle; the personalization UI the branch was built for never renders.
- **Dev-host fallback in prod config** — `directusOrigin` defaults to `dev-dashboard.macro.care` when env var missing (`next.config.mjs:6`).
- **Hardcoded Google Maps key** (`config.js:7`) — rotate and lock to `macro.care` referrers.
- **`og:locale` invalid codes** for new locales (`zh_ZH`, `hi_HI`, `ur_UR`).
- **404 page** mounts Navbar outside ThemeProvider → theme toggle stuck as loading skeleton.
- **axios pinned to 1.8.3** — CVE-2025-58754 (DoS); bump to ≥1.12.0 (low real-world impact here).

---

## 4. Backend / Content Gaps (live Directus, independent of the branch)

**Strengths:** near-100% EN/AR translation coverage on published content; clean taxonomy (categories → specialties → catalog); rich partner schema; good SEO scaffolding (per-entity `seo` + `pages_seo`).

**Gaps:**
- **SEO records missing on published content:** **all 54 specialties** (0/54 have SEO), **21 of 165 treatments**, **11 of 23 destinations**, 6 blogs, 1 partner. Specialties are a major organic-search surface left entirely without meta titles/descriptions.
- **Shallow partner profiles** (of 272 published): **209 have no gallery**, **200 have no phone number**, **63 have no linked treatments**, 12 have no specialties. Thin profiles hurt both conversion and rankings.
- **A few missing images:** 5 published treatments have no image; 1 partner has no logo.
- **Draft backlog:** 47 draft partners, 9 draft destinations (incl. all of Libya), 8 draft treatments, 8 draft categories — content pipeline in progress.
- **`ai_prompts` collection is empty** — no reusable prompt templates configured despite MCP being enabled.
- **AI/MCP settings were mis-set:** `mcp_allow_deletes` was **ON** against a backend with live patient data (now turned off, per your AI-settings file), and the MCP token in use has near-admin scope. A dedicated read-scoped, no-PII role for AI clients is still needed.

---

## 5. Operational Gaps

- **Lead lifecycle is not being maintained.** Of 1,841 inbox leads: **935 (51%) are "pending"**, 418 cancelled, 176 archived, 102 follow-up, 92 intake, 85 in-progress, 28 confirmed — and only **4 marked "completed."** Either leads are going stale or statuses aren't updated. Given 196 bookings exist, the funnel from lead → booking is where the money is; this needs an ops workflow (SLA, assignment, reminders) or automation.
- **No staging environment.** `main` → production is automatic. For a 59k-line change with verified crashes, the absence of a preview/staging deploy and a manual promotion gate is itself the highest-leverage process risk.
- **No CI checks visible** to catch the two missing-import crashes (both are trivial lint/build failures — `useTranslations is not defined` would surface in a build or typecheck).

---

## 6. Opportunities & Enhancements

**Do the country-awareness initiative properly (the strategy is sound; the implementation isn't):**
1. Implement the documented `/[country]/[locale]` routing with edge/GeoIP middleware so country variants are **indexable and cacheable** — this is the whole SEO point and it's currently missing.
2. Add the proposed Directus junctions (`catalog_countries`, `governorates_countries`, `blogs_countries`, `testimonials_countries`, `country_configs`) with `priority_score` so personalization is **data-driven**, not a hardcoded array — and add the missing `partners_countries` (hospitals can't be country-prioritized without it).
3. Wire real currency/WhatsApp/priority per country from `country_configs` instead of placeholders.
4. Gate the cookie behind consent (GDPR/ePrivacy/Saudi PDPL) as the branch's own review flagged.

**Content & SEO quick wins (high ROI, backend-only, no deploy risk):**
5. Generate SEO records for all 54 specialties and the 21 treatments / 11 destinations missing them — this is a large indexable surface currently dark. (Good first job for a scoped AI content workflow via the MCP integration.)
6. Enrich the 200+ partner profiles missing phones/galleries/linked treatments; prioritize the highest-traffic destinations first.
7. Add `MedicalBusiness`/`Physician`/`Hospital` structured data (docs flag these as missing) for rich results.

**Platform hardening:**
8. Add a staging environment + manual production promotion; add a CI build/lint gate (`next build` + `eslint`) that would have caught findings #1, #2, #8.
9. Rate-limit and authenticate the public API routes; move `fields`/`filter` to server-side allow-lists; add a real CSP + HSTS; stop logging PII.
10. Create the scoped MCP role and seed `ai_prompts` with bilingual content templates so editors get safe, consistent AI assistance.

**Product opportunities:**
11. The Healsy app + Macrocare app + website share one backend — a unified content-governance and A/B-testing layer across channels is feasible.
12. The insurance/affiliate "communities" (MyCareEver, Asas, AQA) suggest a B2B2C channel worth a dedicated partner portal and referral tracking.
13. Lead-scoring/automation on the 935 pending leads (auto follow-up, WhatsApp templates, account-manager assignment) directly targets the lead→booking conversion gap.

---

## 7. Recommended Next Actions (in order)

1. **Stop the merge** until P0 items are resolved. If any of this branch is already staged for `main`, hold it.
2. **Git hygiene:** purge the leaked token from history (already revoked server-side); rotate the Google Maps key.
3. **Fastest path to a shippable subset:** the two missing imports (#1, #2) and the deleted CSS vars (#8) are trivial fixes; the WhatsApp numbers (#3) and fake data (#5) need real data or removal; the 16 locales (#6) and title mutation (#7) should be reverted. That alone makes the *non-country* improvements (RTL fixes, dark theme if tested, homepage refresh) potentially salvageable.
4. **Re-scope country-awareness** as a proper server-side implementation per the docs, backed by the Directus junctions — as a separate, staged effort, not this branch.
5. **Backend content sprint** on SEO records and partner enrichment (no deploy risk, immediate SEO value).
6. **Operational:** stand up staging + CI; define a lead-status workflow.

---

## Appendix — Evidence & Access Notes

- Backend audited via the provided Directus token (read-only calls). Field-level permission errors on a few `partners` fields indicate the token is not full-admin but close.
- Leaked token test: `GET /users/me` with `4fou_…0Rea` → **HTTP 401** (revoked).
- Production site verified rendering correctly in both EN and AR (RTL) — the live site is a solid, professional baseline; the risks above are specific to the proposed branch and the backend gaps.
- **EasyPanel was not accessed** — logging in with a password is outside what I can do. To inspect hosting/deploy config, generate an EasyPanel API token (Settings → API) and share it as you did the Directus token, or paste service build/deploy settings and env var *names*. The password shared in chat should be considered exposed and rotated.
- AI/MCP settings updated and applied to the live instance on 2026-07-20; prior values backed up in `directus-ai-settings-backup-2026-07-20.json`.
