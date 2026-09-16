# Resume state — Macrocare

_2026-08-12. Website origin/main = `69e6c0f` (deploy triggered). Mobile app:
branch `security/tls-and-signing` pushed, NOT merged._

## Page-weight round (2026-08-13) — DONE, both live on production

Measured before assuming. Two claims from the earlier audit were re-checked
against production and only one survived:

- **"The full next-intl catalog is serialised into every RSC payload (~45% of
  the document)" — FALSE.** next-intl 4.13 with `<NextIntlClientProvider>` and
  no `messages` prop ships only what client components actually reference: 18
  of 1,192 key names appear in the homepage HTML. The 48% flight payload is the
  serialised component tree plus Directus data, which is normal for RSC. No
  work was done here because there was no problem. Do not "fix" this.
- **"418 KB gzipped homepage JS" — TRUE** (385 KB when re-measured). ~160 KB of
  that is react-dom + react + the Next router and is irreducible.

Shipped:
1. `75b4a27` **libphonenumber deferred off every page.** `<Contact />` is
   mounted in the locale layout and statically imported `CountryCodeInput`, so
   react-phone-number-input's metadata — 51.4 KB gzip, the largest
   non-framework asset — sat in the initial JS of EVERY page. The package
   already resolves to its `min` build, so 51 KB is the floor: the only lever
   is when it loads. `CountryCodeInput` is now a `next/dynamic` wrapper over
   `CountryCodeInputClient`; all 10 call sites unchanged. `ssr:false` is free
   here because the field already gated itself behind `mounted` and rendered
   the same skeleton during SSR. Skeleton and real field share
   `phoneFieldStyles` — keep them identical or the field shifts under the
   visitor on a lead form. Also dropped `react-phone-input-2`, a dead dep.
   Production: 384 -> 334 KB gzip, metadata absent from initial payload.
2. `a7bbfe5` **Material Symbols Google Fonts stylesheet removed.** Render-
   blocking, on every page, for an icon font used by nothing (all icons are
   lucide-react). It also leaked every visitor's IP to Google before the
   consent gate could ask — in five EU markets — directly contradicting the
   comment above it that I had written without auditing the tags beneath.

Checked and deliberately NOT changed:
- Images are already AVIF via the Next optimiser (11 KB at 640w). An earlier
  "134 KB PNG" reading was my own artifact of curling without an `Accept`
  header — send `Accept: image/avif,image/webp` when measuring.
- 16 image preloads on the homepage. Mostly real content images (Directus
  cards). `/images/404.png` is preloaded site-wide but is 6.5 KB — too small to
  justify restructuring the not-found boundary.

Still addressable if page weight is revisited: framer-motion (~38 KB core,
spread over 4 chunks; `LazyMotion`+`m` would cut it but touches every
`motion.` usage) and axios (19.6 KB, replaceable by fetch but `src/utils/api.js`
carries the retry interceptor).


## Mobile app + domain model (this session)

Cloned `MacrocareAI/MCmobileAPPs` (Flutter, 372 .dart files, ~35k LOC, v1.2.7+245)
to `../MCmobileAPPs`. 23-agent analysis, 52 confirmed findings, 10 refuted.
Artefacts: `Macrocare-Domain-Standard.md` (23 definitions + Kind decision + 15
migration steps), `Macrocare-Mobile-Execution-Plan.md` (ordered plan).

### Applied LIVE to Directus this session
- **SEC-04 (P0)** cross-patient health data. Patient policy left
  `junction_directus_users_chronic_diseases` read/update/delete/share AND
  `bookings_medical_records` read completely unfiltered — any of 571 patient
  accounts could read every patient's chronic-disease record and DELETE one.
  Applied the filter the sibling collections already use. 0 unfiltered
  non-create rows remain. Backup: scratchpad/patient-policy-backup.json.
- **PG-03** staff ops comments were being delivered into patient accounts as
  in-app notifications (9 rows on `inbox`/`partners` collections, rendered as raw
  HTML with live admin-console URLs). Patient read on `directus_notifications`
  now restricted to bookings/medical_records/relatives/addresses.
- **inbox.user** created (uuid -> directus_users, nullable, SET NULL) — the
  missing patient<->enquiry link. Patient policy granted scoped read on `inbox`
  (`user = $CURRENT_USER`) with a narrow 20-field allow-list; internal ops
  columns (assigned_to, utm, partner-application fields) stay invisible.
  NOT backfilled: 126 of 2,061 enquiries match an account by email/phone, but
  auto-linking identities without a verification rule could show one patient
  another's enquiry. Needs a verified-claim flow — owner decision.


### Kind architecture EXECUTED on Directus (additive, live)
`partner_kinds` (practitioner / care_provider / channel / platform) + `partners.kind`
backfilled 349/350. `inbox_kinds` (care_request / general_enquiry / partner_application)
+ `inbox.kind` backfilled 2,063/2,063. Folders renamed Providers -> **Partners**,
Leads -> **Inbox**. Snapshots before the change: scratchpad/pre-kind-partners.json,
pre-kind-inbox.json. Verified after: anonymous still gets 297 partners / 168 catalog,
production 200s, and `partners.kind` is NOT yet readable anonymously (not granted to
any public policy) — so no client can accidentally depend on it before we choose to.


### Kind layer wired end-to-end + data-integrity pass (live)
- Granted read on `partner_kinds`(+translations) and `partners.kind` to the
  Website API and public policies.
- Website now gates the sitemap AND the partner detail page on
  `kind.is_website_visible`, FAIL-OPEN on a NULL kind. `macrocare` (kind=platform)
  had a live provider page with a Book CTA and 8 sitemap URLs — it now 404s.
  Commit `6e50d77`, deployed.
- `almehwar-hospital.parent` cleared. It was parented to a DOCTOR, so it counted
  as a branch and was excluded from the sitemap — a real published hospital
  missing from search. The doctor->hospital relation already existed twice over
  (partners_doctors id=64 and the doctor's available_on), so nothing was lost.
- `life-lab-garden-city.kind` set to care_provider (branch of life-lab).
- All partner parent relationships are now structurally valid.
- Sitemap-eligible partners: 294 (297 published - macrocare - 2 branches).

### Data integrity — findings NOT actioned, with reasons
- **Three malformed governorate slugs — DONE.** `Aseer`->`aseer`,
  `Qalyubia`->`qalyubia`, `il`->`hail` (the city is Ḥaʼil/حائل; the slugifier had
  reduced it to two meaningless letters). Redirects shipped FIRST (`a2431a4`),
  slugs renamed in Directus second, loop fix third (`b7d6812`).
  Verified on production: both spellings 200 with hops=0, `il` 200 with hops=1,
  and BOTH spellings emit the lowercase canonical so Google consolidates them.

  INCIDENT + LESSON: the first attempt shipped `Aseer -> aseer` as a Next
  redirect. **Next matches redirect sources case-INSENSITIVELY**, so the source
  matched its own target and /en/destinations/aseer entered an infinite loop
  (`curl -L` reported `final=308 after 50 redirects`) the moment the Directus
  rename landed. Live for a few minutes.
  - A case-only rename CANNOT be a redirect rule. Normalise the slug where it is
    consumed instead — `normaliseDestinationSlug` in both destination pages, in
    BOTH entry points (generateMetadata and the component).
  - **A redirect is only verified if you follow it to a terminal 200.** Checking
    the first hop shows a clean `308 -> /aseer` and looks perfect. Use
    `curl -sL -w "%{http_code} hops=%{num_redirects}"`.

- **9 governorates have a NULL slug** — all draft, so not live. Cheap to fix
  before any of them is published.
- **2 published treatments sit in a draft category**: `hydrotherapy` and
  `nutritional-counseling`, both in `alternative-medicine` (draft). Their pages
  are unreachable. Either publish the category or unpublish the treatments —
  that is a decision about what Macrocare offers, not an engineering fix.
  NOTE: the other 19 "orphans" are `app_service` rows whose categories are draft
  BY DESIGN so they cannot leak into /treatments. Not a bug.
- **Two published blogs share the slug `home-healthcare-with-macrocare`**:
  3eefc213 "Home Healthcare with Macrocare" (Dec 2025) and 6de51e0c "...The
  Future of Medicine Starts at Home" (May 2025). The May one owns the URL; the
  December one is invisible. Rename it or unpublish it as a duplicate —
  editorial call.
- **35 accounts carry `status='relative'`**, a value outside directus_users'
  own enum (draft/invited/unverified/active/suspended/archived), written by the
  app at lib/models/relativeModel.dart:44. DO NOT bulk-change these: setting
  them 'active' would make shadow accounts, created for relatives and never
  intended to log in, into active login-capable accounts. The fix is app-side
  (stop minting shadow users) plus a proper flag. Until then "how many patients
  do we have" has no correct answer — 571 Patient-role rows overstate account
  holders by 35.

### The core structural finding
The website writes `inbox` and NEVER `bookings`; the app writes `bookings` and
NEVER `inbox` (grep for "inbox" in lib/ returns only notificationsModel.dart).
Two disjoint queues for the same business object. 613 distinct inbox emails vs
231 patient-account emails, 26 in common (4.2%).

### Owner actions outstanding
1. **Rotate the Android signing key.** It was committed WITH its password
   (`macrocare_123`) plus the Play App Signing export; the blobs remain in git
   history. New upload key + Play App Signing key upgrade + history purge.
2. **Merge + release `security/tls-and-signing`** as a FORCED update — v1.2.7
   ships with certificate validation disabled, so installed users stay MITM-able
   until they update.
3. Accreditation claims (16 strings, no field records it) — still open.
4. `ourApp.top_doctors` "Top 3% Doctors" and the 24/7 claims — business claims
   this repo cannot disprove; confirm or drop.
5. Revoke anonymous `create` on `directus_files` (permission 621) — the proxy fix
   is deployed, so this is now safe.

Known-and-accepted: the public policy can read `inbox.id` (2,061 uuids, no PII —
first_name/phone/email/message are explicitly forbidden). Leaks enquiry count
only; removing it risks the lead-create path, so left in place.

---

## Deep+wide audit — 25 agents, 8 dimensions (this session)

63 raw findings, **58 confirmed** after two adversarial verifiers each, 5 refuted,
plus 6 from a completeness critic. Full JSON at
`macrocare-next/../scratchpad/audit-result.json` (session-local).

**Fixed and pushed** — `587c179`, `758dbaf`, `48ce851`, `907e91c`, `677d318`:
- Destination/provider "starting from" price was the min of the six most POPULAR
  treatments, not the cheapest — /en/destinations/giza said $3,000 against a real
  $40. Six of 21 priced governorates wrong, x9 locales, in visible copy AND
  FAQPage JSON-LD. entityTreatments now returns minPriceBase over the whole scope.
- FAQ prices are USD-anchored ("$44 (≈ €40.48)") so two crawls of one canonical
  URL agree, while still matching the visible text Google requires.
- Truncated lists were phrased as complete sets (4 cities for a treatment offered
  in 18; 5 specialties for a hospital with 45).
- "Patients typically save 40-80%" and "we partner ONLY with internationally
  accredited hospitals and board-certified physicians" — neither is derivable
  from any field the platform holds. Rewritten in 9 locales.
- A single Directus timeout hard-404'd 9,033 of 9,863 sitemap URLs for 6h: five
  detail routes reported "absent" and "fetch failed" identically. Sitemap slug
  helpers swallowed failures into [] — and sitemap.xml is prerendered at build,
  so that baked in until the next deploy.
- **Consent gate**: Clarity session replay + GA4 ran unconditionally in 5 EU
  locales with no consent mechanism. Now opt-in, nothing third-party loads first,
  preconnects removed, withdrawal via a footer link. GA4 was also mounted twice,
  making bounce/engagement unusable — now once.
- "Unnamed Destination" for 30 of 47 featured cities in 7 locales.
- 4 API routes answered malformed bodies with 500; /api/governorates 500'd on any
  malformed countryId; provider reviews 403'd on all 294 pages (`body` vs `quote`).
- Blog dates were "Aug 6.2026" everywhere and "أغسطس 2026.6" in Arabic.

**Directus changes applied live**:
- Public read on `directus_files` no longer includes the "Inbox folder, last 1
  hour" branch — patient documents were world-readable for an hour after upload,
  with the patient's name in the filename. Backup of all 11 permission rows in
  the session scratchpad.
- 5 exposed files (a 45KB `set.php`, four `.jpg`/`.png` that were actually HTML)
  moved to a private "Quarantine - review" folder. All 403 now. Preserved rather
  than deleted — uploader is an internal account, so this may be internal testing.
- 140 translation rows trimmed of stray whitespace.

## Open — needs Hassan

1. **Accreditation claims.** 16 further strings claim JCI/ISO accreditation and
   board certification ("JCI & ISO Vetted Only", "Accredited board surgeons",
   "Only facilities meeting our strict criteria are included"). The `partners`
   collection has 47 fields and **none** records accreditation, licensing or
   certification. Either Macrocare holds these records outside Directus — in
   which case add an `accreditations` field and show them per provider, which is
   strictly better for SEO/AEO/trust — or the claims must go. Not changed
   unilaterally: it is brand positioning.
2. **Revoke anonymous create on `directus_files`** (permission id 621) once
   `587c179` is deployed. The partner-join form used to upload straight from the
   browser, which is why the permission exists; it now goes through /api/files.
   Order matters — revoking first breaks partner onboarding.
3. **Lock the origin to Cloudflare.** cf-connecting-ip is trusted for rate
   limiting (correct — the edge overwrites it), but a request sent directly to
   the origin can forge it. Fix is Cloudflare Tunnel or an IP allowlist, not code.

## Also fixed after the first pass — `cb65b65`, `a16e8af`, `593d5a8`, `112646c`

- BookNow had no in-flight submit guard (half the platform's leads); the site-wide
  Contact form attached no partner/treatment/destination, so 138 contact_us leads
  were invisible in the partner's own Directus view; destination and
  treatment-by-city pages never registered their entity at all.
- Brand fonts TTF -> WOFF2: 1.38 MB -> 509 KB on every page. NOT subset — that
  would break /ru; Cyrillic coverage verified intact and rendering checked on
  /ru and /ar.
- og:image declared 1200x630 on every page regardless of the file. The default
  was the 6260x1652 / 339 KB wordmark. New real 1200x630 card, and `ogImageUrl`
  makes Directus serve the crop so the declaration is true (verified: Directus
  returns a 1200x630 JPEG). Matters because WhatsApp is the main lead channel.
- robots.txt AI-crawler groups carried only `allow: /`, explicitly inviting ten
  bots into /api/, /admin/, /private/ and the noindexed form pages.
- Site search now reaches the 54 specialty and 23 category hubs.
- Sitemap no longer gates destinations on is_featured (6 live pages were absent
  while 756 of their child URLs were listed).

## Still open from the audit (not yet fixed)

P1: 418 KB homepage JS (the whole page is a client component; framer-motion is
outside optimizePackageImports).
P2 (~25): no mobile-app handoff (no universal links / App Links — needs the Apple
Team ID and the Android signing fingerprint); the full next-intl message catalog
is serialized into every RSC payload (~45% of each HTML document); the navbar
makes two uncached browser-side Directus calls per page view; BookNow modal has
no dialog semantics or scroll lock, so the app-download popup can fire on top of
a half-filled booking form; the WhatsApp FAB's mobile size ruleset never applies
and it covers the primary mobile CTA; no skip link anywhere; CMS rich text pasted
from ChatGPT injects a literal `dark` class, rendering body copy at 1.4:1 on 22
pages; duplicate blog slug; 2 treatments orphaned by a draft category; uppercase
`Aseer` governorate slug shipping into the sitemap (needs a redirect, so not a
pure data fix).

## Awaiting deploy (2 commits)

`1e4ad6c` **FAQPage on the remaining ~7,800 entity URLs** — provider (588), specialty (488),
destination (213) and treatment-by-city (6,507) pages had none. `src/utils/entityFaq.js` builds
each set from data the page already resolved; a question with missing inputs is dropped.
Three counting bugs fixed on the way: `getPartnerTreatments`/`getDestinationTreatments` truncate
to 6 for the card rail, so they now return `total` separately (Cairo reads "101 treatments", not
"6"); the destination provider count was the hospitals-only sidebar list capped at Directus'
default 100 (Cairo: 24 hospitals vs 167 published providers), now a real aggregate; and four
answers claimed "each listed on this page", true only on the treatment-by-city page.
Also: `INTL_LOCALE.ar` pinned to `ar-EG-u-nu-latn` — CLDR defaults `ar-EG` to Arabic-Indic
numerals while next-intl formats ICU `{count}` with plain `ar` (Latin), so one sentence read
"١٬٠٠٠ US$" beside "167 providers". `tests/numberFormatting.test.js` locks it.

`cf7e787` **Internal link graph closed.** Destination treatment cards now point at
`/destinations/<city>/<treatment>` (those 6,507 URLs had 2 inbound links each and were otherwise
sitemap-only); provider pages link their specialties and city in both layouts; the hospital
header carries the city and up to 8 specialty links, because the Departments tab panel is mounted
only when open and its links were absent from the served HTML entirely. Plus: a transient
hospitals-fetch failure was being cached for 6 hours (emptying Cairo's 24 provider links), and
`utils/api.js` now retries reads — GET/HEAD, network errors and 5xx only, 2 attempts with
backoff. Writes are never retried; 4xx is never retried (a 403 here is per-field permissions).

## Applied directly to Directus (live now)

`scripts/directus-trim-names.py --apply` trimmed **140 translation rows** across specialties,
catalog, partners, governorates, categories and districts. Stray leading/trailing spaces are
invisible in a paragraph but these names go into `<h1>`, `<title>`, breadcrumbs, schema.org
`name` and FAQ questions — Arabic rendered "طب القلب ؟", a space before the question mark.
`cleanName` in `config.js` also normalizes at the point of display, so new dirty rows cannot
reintroduce it. Re-run `--check` any time; it now reports 0.

## Live production facts (re-verified after the Kind migration)

- sitemap 9,863 URLs · search returns treatments and excludes app services · all key pages 200
- `filter[kind][_eq]=treatment` and `filter[kind][is_website_visible][_eq]=true` both return 149
  published rows — the data-driven filter is proven equivalent to the literal it replaced

## Shipped this session

**Arabic showing English (systemic).** 28 Directus field lists selected `translations.<field>`
without `translations.languages_code`, so `preferLocaleTranslation` was a silent no-op and the
en-US fallback row won. Fixed in 9 files. Verified: Cardiology→طب القلب, landmarks Arabic,
Egypt→مصر. Every added field was permission-checked before shipping.

**Kind architecture (the big one).**
- `catalog_kinds` keyed by SLUG (not uuid) so `catalog.kind` stays a varchar and the App/Healsy
  are byte-identically unaffected. 6 Kinds seeded, EN+AR, capability flags, route_prefix.
- `categories_kinds` M2M — categories are SHARED across Kinds. Decided on evidence: `general`
  already spans 3 Kinds; `categories.slug` is globally unique; and cross-sell requires one
  Cardiology to carry both Treatments and Devices. 26 junction rows backfilled, 0 catalog edits.
- Per-Kind fields on catalog + partners_catalog, hidden by NEGATIVE (_nin) conditions so a new
  admin-created Kind is safe by default.
- `catalog_translations.symptoms_and_causes` / `diagnosis_and_treatment` required → false
  (metadata only; columns were already nullable, 16-17 rows already NULL).
- Frontend: all five hardcoded `treatment` literals → `is_website_visible`. New read layer at
  `src/utils/catalogKinds.js`.
- **product/device are is_website_visible=false ON PURPOSE** — no product content exists yet.
  One CMS toggle exposes them when it does.

**Provider-catalog deletion, done safely.** Nobody but Super Admin could delete. Granted to
Administrator + Partner (self-scoped). Booking history protected: `bookings_catalog` is an M2A
with NO foreign key, so deleting orphans line items. NOTE: filter-trigger flows DO NOT intercept
items.delete on Directus 11.17.4 here (proved with an unconditional throw as entry op) — so the
guard is an `is_booked` flag maintained by an ACTION flow, with the delete permission filtering
on it. 85 listings protected. Verified 3 ways with a real Administrator token.

**Other fixes.** Advisory expert photo 403 (folder=NULL — same bug class as before; any upload
outside "1. Public" is invisible to visitors). Opportunity summary → true WYSIWYG rich text with
`summaryPlain` split out for meta/schema/card. Arabic expert names (translated name + fallback).
"Treatments by Dr X" vs "at Hospital" in 9 locales; fixed Turkish calling every org a "clinic".
Markdown leaking onto a live page (gallbladder brief, 8 locales). Healsy channel archived.
Header logo↔nav spacing. Studio IA = your 8 primitives. inbox.assigned_to + converted_at.

## Next, in order

1. **Kind navigation + listing pages** — build against real product content, not speculatively.
   Full design in the workflow reports (scratchpad/rep-kind-frontend.md).
2. **Treatment page revamp + journey** — full investigation + section-by-section design exists
   (scratchpad/rep-treatment-journey.md).
3. Content: 54 specialty SEO records; app-service prices under the `macrocare` partner.

## Decisions still yours

Payments PSP · medicines/devices regulatory sign-off · URL renames (/diseases/) · staging +
deploy-webhook repair · partner/blog translation expansion beyond en/ar.

## Security — rotate

Neo4j Aura `7e93ec88` password · static bearer tokens inside the Directus flow
"[2] Create Countries" (dev.healsy.care + team.datac.com) · the Directus admin and EasyPanel
tokens shared in chat.

## Rollback insurance

`scratchpad/schema-snapshot-pre-kinds.json` (827KB, pre-migration full schema).
Content snapshots: `summary-backup.json`, `brief-backup.json`.
NOTE: the session scratchpad is temp storage — copy anything you want kept.

═══════════════════════════════════════════════════════════════════════════════

# Resume state — platform evolution (task: agnostic catalog/partners/naming), paused on session limit

_2026-08-10 ~09:00 Cairo. Hassan: "hold safely until limit will reset" (resets 9:20am Cairo)._
_The older localization-wave resume guide is preserved below the ═══ divider._

## Where things stand

**Production is green and matches origin/main = `1bb38ee`.** Everything through the
FX-disclaimer/a11y batch is deployed and verified live. Nothing risky is in flight.

**Directus changes COMPLETED this session (all additive, all verified live):**
- `catalog.kind` created: string, default `treatment`, choices treatment | app_service |
  subscription | meta | product(reserved) | device(reserved). Backfilled all 178 rows:
  158 treatment, 18 app_service, 1 subscription (macrocare-plus), 1 meta (medical-tourism).
  Added `kind` to Administrator catalog-update field list (perm #113). Public read works
  (catalog read is `*`): filter kind=app_service returns chat/call/home-nursing/…
- /translations: partner-type labels now exist in ALL 9 locales (was en+ar only — the App's
  "Partners Types" webhook threw for the 7 new locales). Fixed `centers` ar-SA معمل→مراكز;
  added missing `status` en-US row.
- Studio naming layer (cosmetic, API keys untouched): en-US display names + notes —
  governorates→"Destinations (Cities)", inbox→"Leads", partners→"Providers (Medical
  Network)", categories→"Treatment Categories", specialties→"Provider Specialties",
  channels→"Sales Channels", advisory collections, seo/pages_seo, features/testimonials notes.

**Hassan's model clarification (fold into the design):** app services are ordinary catalog
items whose PROVIDER is the Macrocare partner itself (slug `macrocare`, sole
medical_tourism_agency) via partners_catalog, like any other partner. Measured: that partner
has **0** partners_catalog rows today — populating them (real prices) is a CMS/business task.
`kind` therefore stays a presentation/channel discriminator, not a data-model split.

## Uncommitted working-tree state (macrocare-next)

`src/utils/sitemap.js` holds a PARTIAL edit from a subagent that died at the session limit.
Its brief was: (1) per-row locale subsets for partner+blog sitemap entries (stop advertising
~7 noindexed locale variants per row; localeEntries already accepts a `locales` array — copy
the advisory emitters' pattern from getOpportunitySlugs/getAdvisoryExpertSlugs); (2) add
filter[kind][_eq]=treatment to the catalog + treatment×destination emitters with graceful
retry-without-filter on 400/403 (same pattern as the date_updated retry).
Last agent note: "Both auth paths work. Now the catalog kind filter." → Task 1 possibly part-
done, Task 2 likely untouched. **On resume: `git diff src/utils/sitemap.js` FIRST; finish or
redo by hand; never revert blindly — the diff may be correct work.**

## Remaining execution plan (frontend, none started)

1. `utils/PartnerTypes.js` → single registry for all 14 partners.type values
   {value, labelKey, isPerson, schemaType}; consume in the 5 hardcode sites:
   PartnerCard.jsx TYPE_LABEL_KEY, destinations/[destinationId]/[catalogSlug]/page.jsx
   TYPE_LABEL_KEY, MainComponent.jsx types+validTypes, PartnerImage.jsx PERSON_TYPES,
   partners/[slug]/page.jsx doctor/else binary → type→(layout, schema) map.
   isPerson = {doctor, nurse, online_consultation}. Schema map: person→Physician;
   pharmacy→Pharmacy; dental_center→Dentist; laboratory+radiology_center→DiagnosticLab;
   clinic/poly_clinic/centers→MedicalClinic; hospital+default→Hospital;
   medical_tourism_agency/home_care_services/virtual_care→MedicalBusiness.
   utils/Seo.js: ONE parameterized org-schema builder, keep fabrication guardrails.
2. partnerTypes locale labels for the 6 unsurfaced types × 9 locale files (reuse the exact
   wording from the Directus TYPE_LABELS in scratchpad/naming-layer.py — same translations).
3. filter[kind][_eq]=treatment in: MedicalDetailsStep.jsx dropdown (TODAY offers Chat/Call/
   Vitamin Drip as bookable treatments — confirmed live), /api/catalogs list mode,
   /api/search catalog bucket (returns none today, harden anyway).
4. Footer /partners label 'Partners' → 'Medical Network' (9 locales); fix ar
   Common.Procedures 'التخصصات' → 'الإجراءات'.
5. Gate: npm test && npm run build && SMOKE_START=1 node scripts/smoke.mjs, push (auto-deploys).
6. Write Macrocare-Platform-Evolution-Design.md for Hassan (findings + decisions below).

## Decisions that belong to Hassan (do NOT action unilaterally)

- Populate Macrocare-as-partner partners_catalog rows for the 18 app services (real prices).
- Medicines/devices: `kind` values reserved; listing/selling medicines has regulatory
  implications — needs explicit product decision before any UI.
- URL renames from the 2026-07-20 glossary (/diseases/ segment, [treatmentSlug]→[categorySlug],
  categories+specialties merge) — SEO-affecting; need sign-off + redirect plan.
- advisory_experts→partners merge: deliberately NOT merged (separate permission surface,
  untranslated-name convention are features).
- Live credentials sitting in Directus flow "[2] Create Countries" (static Bearer tokens for
  dev.healsy.care and team.datac.com in flow JSON) — rotate + move to $env.
- The 6 understanding-workflow reports live in the session scratchpad (reader-0..5.md) —
  the do-not-break lists are the valuable part; copy into repo docs on resume if still present:
  /private/tmp/claude-502/-Users-hkhalid-Claude-Projects-Macrocare/098d90c9-8b99-404c-938e-2d58b8f3f31d/scratchpad/

## Verify-first on resume

`git status` in macrocare-next (expect only sitemap.js dirty); https://macro.care/en healthy;
public query filter[kind][_eq]=treatment returns 158 rows.

═══════════════════════════════════════════════════════════════════════════════

# Macrocare — session resume state

_Last updated: 2026-08-03. **Production is healthy** — 20/20 page types return 200 across
en/ar/de, genuinely server-rendered, hard 404s intact. Everything is pushed to `main`._

> **Incident, same day (~10 min of 500s on every page).** A refactor split the `isDev` flag into
> three intent-named flags. The edit was scripted with `str.replace` and removed a `const isDev`
> declaration that was still referenced 20 lines below, in a *different scope* from the one that
> remained. `next build` compiled it, all 137 tests passed, CI went green, and every locale page
> threw `ReferenceError: isDev is not defined` at render. Reverted (`2dd5aea`), redeployed,
> recovered. The signal missed: a local production build served 150 KB instead of production's
> 357 KB, and that was explained away as "different data" rather than investigated.
> **Fixed for good:** `scripts/smoke.mjs` boots the build and asserts no route 5xxs, and it now
> gates every push. Verified it fails 13/16 routes when the offending commit is re-applied.

---

## ✅ Resolved: the six-page SSR failure (was the standing production issue)

Partner detail, treatment detail, treatment category, destination detail, terms and privacy did
not server-render in production. Root cause, fix and verification are in
`SSR-FAILURE-FINDING.md`. In short:

`HtmlContentRenderer` → `isomorphic-dompurify` → `jsdom@29` → `html-encoding-sniffer@6` →
`@exodus/bytes`, which is **ESM-only**. Node gained `require(esm)` in **22.12**; production runs
**v22.11.0**. `npm install` only warns on unmet `engines`, so it installed and failed at render.
It never reproduced locally because this machine runs v22.23.1.

Fixed by `"overrides": { "jsdom": "^26.1.0" }` — jsdom 26 needs only Node ≥18 and uses the
CommonJS chain, so `@exodus/bytes` leaves the tree entirely. Sanitisation verified intact.

Consequences, all now live:
- All six routes serve real HTML (`h1=1`, `main=1`, 3 tab panels on treatment detail).
- The route-level `loading.jsx` preloaders are **gone** — that change finally stuck.
- The long-standing **soft-404 is fixed**: unknown slugs return a real 404.
- A second bug found in passing: the root `not-found.js` rendered `<Navbar />` (→ `RegionPicker`
  → `useCountry()`) outside `CountryProvider`, so any locale-prefixed URL matching no route
  returned **500 instead of 404**. Fixed.

**Still worth doing:** raise Node to ≥22.13 in the EasyPanel build config. `engines.node` and
`.nvmrc` are set in the repo but EasyPanel pins Node itself and ignores both. Once Node is
current, the `jsdom` override can be dropped.

Deploy trigger (EasyPanel, provided by Hassan — treat as a secret):
`POST http://34.18.125.16:3000/api/deploy/0f8a355805cab608d45a4e164d7f34cbf854a83488f69bc9`

---

## What shipped today

All 13 items of the original request are complete. Beyond them:

### Lead generation — 19 fixes, driven by auditing all 1,962 rows in `inbox`
Full detail in `LEAD-GENERATION-AUDIT.md`. The ones that mattered most:

- **Two of the three main forms never captured an email.** `contact_us` at 0% of 653 leads. The
  acknowledgement flow keys on email, so ~40% of recent leads got no acknowledgement at all.
- **Nothing recorded where any lead came from.** New `inbox.source_url` + `inbox.utm`, captured
  in middleware (the landing request is the only moment `utm_*` exists), first-touch, 90 days.
- **The funnel was inverted.** The programmatic per-city pages — built for "cost of X in Y" —
  linked to the 6-step form that produced 21 leads in 13 months, while the 4-field `BookNow`
  modal that produces 49% of all leads wasn't on them. Now it is, carrying treatment + city.
- **Abandoned quotation forms now produce leads** via `sendBeacon`, filed as `status: initial`.
- **`/api/inbox` no longer forwards whatever it's handed** — known form types, length caps,
  parseable email, dialable phone. Deliberately does *not* require phone-or-email (~5% of genuine
  leads have neither).
- Three listing pages had **no lead path at all**; they now share a CTA band.
- Privacy notice at the point of collection on the forms that lacked one (5 EU locales).

### SEO / AEO
See `SEO-AEO-REVIEW.md`. Removed fabricated medical-review claims and a hardcoded
"NoninvasiveProcedure" on every treatment; fixed `inLanguage` (every non-English page declared
itself English) and a `SearchAction` pointing at a param the site ignores; added real
`AggregateOffer` prices; one `h1` + `main` on every page type; 19 placeholder treatments
noindexed by a self-healing rule.

### Infrastructure
- **The six-page SSR failure is fixed** (see above) — real HTML and hard 404s at last.
- **CI is green for the first time in this repo's history.** `package-lock.json` was gitignored,
  so `npm ci` failed before any test ran — 137 tests and a build had never gated a commit on a
  repo that auto-deploys to production. Fixed in `89f5529`.

### Directus (applied to production)
- `inbox.locale`, `inbox.source_url`, `inbox.utm` created **and granted write permission** — see
  the trap below.
- Lead emails rebuilt as `build_lead_email` / `build_ack_email` **Run Script** operations.
- Localisation wave **completed: 68.4% → 100%** (~1,900 rows written by 25 parallel agents).

---

## Sitemap: a third of the site was never submitted to Google (FIXED, live)

Partner detail, treatment category and destination pages were **all** missing from
`sitemap.xml` — 3,096 of 12,411 URLs, including every one of the 283 provider pages.

The sitemap asked for `slug,date_updated`. Directus permissions are **per-field**, and the
site token is denied `date_updated` on `partners`, `categories` and `governorates` (it is
allowed on `blogs` and `catalog` — which is exactly why only those two ever appeared).
Directus rejects the *entire query* over one forbidden field, so each of those collections
returned zero rows. All of that to obtain a field that only feeds `<lastmod>`.

It stayed invisible because the failure branch logged only outside production. A silently
empty collection looks identical to a small site.

Fixed in `765b5b3`: `fetchFromDirectus` retries without `date_updated` when a request fails,
and now warns in production on any failure instead of returning `[]` in silence. Verified
against production's own scoped token before pushing (9,315 → 12,411) and again live, with a
30-URL random sample across the whole sitemap all returning 200.

**Optional follow-up:** granting read on `date_updated` for those three collections restores
`<lastmod>` as a crawl hint. Not done — a code fix that self-heals beat changing production
permissions.

---

## Image delivery: responsive Directus imagery (shipped `b2afcb7`, live)

Every Directus image used to ship as the original upload. `PartnerImage` — the most-rendered
image on the site — requested `format=webp&quality=100` (often *larger* than the source) with
`unoptimized`, so a 300px phone card downloaded whatever was uploaded. The homepage fed 48px
thumbnails from PNGs up to 1.5 MB.

Fix: `src/utils/directusImageLoader.js`, a next/image loader mapping each srcset entry to a
Directus transform (`?width=&quality=75&format=webp`). Directus resizes (it has its own asset
cache), the browser fetches directly, the Next container spends no CPU. Verified live: partner
listing serves real srcsets, zero `quality=100` remain, a 640w entry returns a 51 KB WebP.
SVGs pass through untransformed by Directus — that is correct, not a bug. First request for a
new size is slow (~15 s cold transform), then cached — expected, per size per asset, once.

Known cosmetic leftover: the plain `src` fallback attribute is the 3840w variant (browsers with
srcset never fetch it). The in-app browser pane cannot fetch cross-origin subresources — verify
image loading with curl or a real browser, not the pane.

---

## Partner plans were invisible in production (FIXED, live — Directus-side)

`/api/partner-plans` returned **403** in production, so the join-as-partner pricing section
(a revenue path) rendered without plans. The 4 published plans existed since 2026-02-01 —
patients simply couldn't see them.

Third instance of the same disease: read permissions on the five `partners_plans*` collections
existed on two policies, but **not** on the one the production token actually uses. The mapping,
worth keeping: production `DIRECTUS_TOKEN` → user "Clientside" → role **"Website API"** → policy
`86a39e69-f7aa-4dd8-9302-ba36ed1c407f`. Granting to any other policy does nothing for the site.

Fixed by cloning the read-permission shapes (field lists + rules) from policy `abf8a154…` onto
the Website API policy for: `partners_plans`, `partners_plans_translations`,
`partners_plans_features`, `partners_plans_features_partners_plans`,
`partners_plans_features_translations`. Verified: the endpoint returns all 4 plans with features,
and the live pricing section renders them.

Also removed in `0554aec`: five dead API routes (`RandomDoctors`, `blog`, `partners`,
`testimonials`, `medical-tourism-options` — zero callers, all 404 in production now, live routes
unaffected) and ~6 MB of unreferenced PNGs; the last raw heavy `<img>`s now go through next/image.

---

## Advisory service + investment opportunities (live)

`/advisory` (all 9 locales, footer-linked, sitemapped, deliberately NOT in the patient nav):
the Healthcare Investment & M&A Advisory offering with a short B2B inquiry form flowing through
the existing inbox pipeline as `form=advisory_inquiry`.

Opportunities use a **two-tier model mirroring treatments** (Hassan's design):
- `opportunity_catalog` — 6 seeded definitions: category (`medical_asset`|`project`) × intent
  (investment/sale/rent | seeking_fund/seeking_partner/seeking_asset), names translated ×9.
- `partners_opportunities` — the actual listings: `partner` (NULLABLE — empty means represented
  by Macrocare Advisory), catalog ref, `asset_kind`, `amount_usd` (empty renders "On request"),
  gallery, translations (title/location/summary/inclusions/exclusions — one item per line).
- **Team workflow: create a row in `partners_opportunities`, set status=published — the card
  appears on /advisory within 15 minutes** (ISR revalidate 900s). "Verified" badge = owning
  partner is published. The section is hidden while no listings are published — by design.
- Permissions were granted to the **Website API policy** as part of the schema change (all 5
  collections). The util attaches `DIRECTUS_TOKEN` — these are NOT public-role readable.
- One draft row exists ("RENDER TEST — do not publish", id 051ba25a…) used to verify the render
  path end-to-end; publishing it makes the section appear. Delete or reuse it.

---

## Investment & M&A Advisory (`/advisory`) — live, with real data

B2B revenue line alongside the patient platform. Discoverable from the **navbar**
("Investments"), a homepage investor band, and the footer.

- **Experts section**: the 5-person advisory team from Macrocare's own reference material.
  Initials avatars (brand gradient) until real portraits are uploaded — deliberately not stock
  photos of strangers. Contact band carries the advisory phone/email + Schedule a Meeting.
- **Opportunities**: five REAL listings, each individually opened and verified active before
  being written — Zagazig hospital (EGP 690M), Abu Dhabi medical centre + 3 pharmacies (AED
  6.5M), Khor Fakkan multi-specialty centre (AED 15M), Istanbul hair-transplant clinic (EUR
  4.5M), Ras Al-Khaimah medical centre (AED 800K). Two more candidates (Istanbul hospital,
  Medina clinic) were REJECTED because their transactions had concluded.
- **`ext_ref`** on `partners_opportunities` stores each listing's source URL. Internal only —
  never rendered.
- **Macrocare now exists as a published partner** (`slug=macrocare`, type
  medical_tourism_agency, id `d7a2ba02-…`). It did not exist before; opportunities link to it,
  which is what drives the "verified" badge (derived from partner status, never a free claim).
- Amounts are stated in the listing's ORIGINAL currency in every summary, with a USD
  normalisation for sorting/display. Do not restate converted figures as if they were the
  asking price.

---

## Traps worth not rediscovering

- **Creating a Directus field is only half the job.** Permissions are per-field, and a
  create-permission with an explicit field list does not pick up new fields. `inbox.locale`,
  `source_url` and `utm` were being silently dropped until the permission was granted. Found only
  by submitting a real lead and reading the row back. `scripts/directus-lead-fields.py --check`.
- **`operations.resolve` is UNIQUE in Directus.** To splice a node into a flow: create it
  detached → move the incoming edge → attach.
- **Double-curly tags must not appear ANYWHERE in a flow operation's options — not even in
  code comments.** Directus runs the options through its template parser BEFORE executing; a
  stray empty tag inside a comment made `build_lead_email` reject with a SyntaxError and
  silently killed every internal lead email for a day (fixed 2026-08-04). The earlier version
  of this note claimed tags are "not interpolated" in exec code — that was wrong and caused
  the outage.
- **Lead emails come from Run Script operations, not the mail templates.** Edit the script.
- **`.env` locally sets `APP_ENVIRONMENT=development`**, so `next start` still hides
  `StructuredData` and GA. A local "production build" test is not a production test.
- **Don't grep pages for "went wrong"/"schief"** as an error signal — it's inert ErrorBoundary
  text in every RSC payload.
- **A green build and 137 green tests do not mean the site renders.** A layout that references an
  undeclared variable compiles, tests clean, and 500s on every page. This shipped once — see the
  incident below. `node scripts/smoke.mjs` now runs in CI and is the guard.
- **Do not edit JSX with regex/`str.replace` scripts.** Removing a `const` declaration whose
  variable was still used further down is exactly how the outage happened. Read the file, edit it,
  and render a page before pushing.
- **Directus permissions are per-field, and one forbidden field kills the whole query.**
  This bit twice: silently dropped lead-enrichment fields, then silently removed a third of
  the sitemap. When a Directus query returns 0 rows, suspect a field before suspecting a filter.
- **The site's `DIRECTUS_TOKEN` is scoped, not admin.** It is correctly limited to published
  content — verified by asking the public API for every draft slug and getting nothing. So the
  API routes that forward client-supplied `fields`/`filter` to Directus are untidy but are not
  a data leak; the permission layer bounds them.
- Governorate slug `il` is Ḥaʼil, Saudi Arabia — not Israel.

---

## Open items

**Needs Hassan / a decision**
- **Raise Node to >=22.13 in EasyPanel**, then drop the `jsdom` override from package.json.
  The builder is **nixpacks 1.34.1** (confirmed via the EasyPanel API), which resolves a Node
  *major* from a pinned nixpkgs — which is why `.nvmrc` and `engines.node` are both ignored and
  production landed on 22.11. Changing it means `NIXPACKS_NODE_VERSION` on the service. Not
  attempted: the jsdom override already fixes the failure, and a bad build config breaks deploys
  on a stack with no staging.
- Rotate the Directus admin token, the EasyPanel deploy trigger, **and the EasyPanel API token**
  (all three shared in chat). The API token is stored at `~/.macrocare-easypanel.env` (mode 600).
- CMS content decisions in `CMS-CONTENT-ISSUES.md` — the mechanical defects are already fixed;
  what remains needs an editor (wrong-entity copy, credential mismatches, name romanisations).
- `is_it_join_partner_if_not_resume` is orphaned in the internal-email flow, so partner signups
  generate a patient-lead email. Predates this work; left alone deliberately.
- The 6-step quotation form: submitting after step 1 would change when emails fire.
- **No staging for the production stack.** `macrocare-frontend/dev` exists in EasyPanel and tracks
  the `dev` branch, but Hassan confirmed the dev frontend and backend live on *different*
  infrastructure — it is not a mirror of production and was deliberately left untouched. Every
  push to `main` still reaches visitors with only CI between.

**Ready to continue**
- ~~Localisation~~ — **DONE: 6,040/6,040 rows (100%)** across all 5 collections and 8 languages.
  Verified live: `/de` and `/fr` treatment pages render localised title + description, correct
  canonical, `og:locale`, and the full 10-tag hreflang set.
  `python3 scripts/seo-translation-wave.py status` re-checks at any time; it will report 0
  missing. New entities added to the CMS later will show up there as a fresh gap.
- ~~`CountryProceduresSlider` is dead code~~ — **DONE.** Deleted with 10 other unreferenced
  components (~760 lines). The one worth naming is `MedicalReviewBadge`: it defaulted to
  "Macrocare Medical Team" / "Certified Medical Review Board" / today's date, all fabricated.
- ~~`/api/search` has no rate limiting~~ — **DONE.** 60/min per IP; verified live (60 × 200,
  then 429). It fanned one request into three Directus queries on every keystroke.
- Treatment × destination has no pagination (`limit=-1`).
- ~250 unused locale keys (dynamic resolution makes static pruning unsafe).
- The `isDev` flag in `src/app/layout.js` and `src/app/[locale]/layout.jsx` still answers three
  questions at once — may this be indexed, should GA load, should StructuredData render. Splitting
  it is right in principle but gains production nothing (behaviour is identical there), and the
  attempt is what caused the outage. Only worth redoing alongside a real staging mirror.

---

## Commands

```bash
npm --prefix macrocare-next run dev      # dev server (or preview_start "macrocare-next")
npm --prefix macrocare-next run build    # the pre-merge gate
npm --prefix macrocare-next test         # 137 tests
```

Directus admin token lives at `~/.macrocare-directus.env` (mode 600, outside the repo):
`set -a && . ~/.macrocare-directus.env && set +a`
