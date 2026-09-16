# Macrocare — funnel audit (August 2026)

Read-only audit of macro.care across demand -> visitor -> lead, run as a
six-dimension sweep (SEO/indexability, lead funnel, i18n/RTL, mobile UX,
security/privacy, data-flow correctness) with **three independent adversarial
verifiers per finding**, each instructed to refute by default. 145 agents.
Only findings that survived refutation appear below; severities are the
verifier-corrected medians, not the finder's original claim.

Method note: this structure exists because a plausible, specific and confidently
worded finding from an earlier pass ("the full next-intl catalogue is serialised
into every RSC payload") turned out to be false when measured. Treat an
unverified audit claim as a hypothesis.

## Status

FIXED and live on production (verified on production, not just locally):
- **#1 Cloudflare AI-crawler block — CLOSED by Hassan.** Re-verified: GPTBot,
  OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-SearchBot, Claude-User,
  PerplexityBot, meta-externalagent and Googlebot all return 200 with the full
  ~253 KB page; /llms.txt 200 (8.5 KB) and /sitemap.xml 200. robots.txt and
  reality now agree. This was the largest lead-channel item in the audit.
- **#2 phone-validation latch** (`206fb9b`) — SA/TR/DE pastes now enable submit;
  partial "+20" still blocked. Pinned by tests/phoneValidation.test.js.
- **#3 blank provider names in 7 locales** (`73d0202`) — 5-of-7 blank -> 0, and
  ar still renders Arabic (the check proving the en-US fallback did not displace
  real translations).
- **#4 pager hrefs** (`8a78209`) — a crawler following pager links now reaches
  **236 of 240** blog posts, up from 7. Partners deliberately excluded: its
  server ignores ?page= (page 1 and 2 return byte-identical links), so hrefs
  there would publish ~25 duplicate URLs. Moving partners' pagination into the
  URL is the prerequisite and is still open.
- **#6 consent banner burying the Book CTA** (`fb2e15f`) — tapping "Book" hit
  "Decline"; now 0px overlap, hit test returns BUTTON "Book". Also fixed the
  WhatsApp tooltip eating taps for 5s after every client navigation.
- **#8 homepage description** + **#14 sameAs** (`99986d3`) — description was
  English in 8 of 9 locales (only Arabic consulted the CMS); sameAs advertised
  handles the business does not own (twitter.com/MacrocareApp 404s) while the
  footer linked the real ones. One shared list now feeds footer, schema and
  llms.txt.
- **#9 entity fallback description** (`8b71172`) — was half-translated
  ("Kardiologie — top hospitals..."), now fully in-language on ~750 URLs.
- **#10 name validation** (`6a9ec0d`) — O'Brien with the iOS smart apostrophe,
  محمّد with tashkeel, "Mohamed A. Ali" and Jean-Luc were all rejected on step 2,
  before any contact detail was captured. Verified on production: all four now
  accepted, 12345 and a@b.com still rejected.
- **#11 cached failure sentinels** (`31b8bd6`) — three sites where the catch sat
  INSIDE unstable_cache. Also replaced 13 hand-rolled getSeo wrappers, all of
  which made the same mistake, with one getCachedSeo helper.
- **#5 phone field mobile ergonomics** (`f203a41`) — 14px input (iOS auto-zoom)
  -> 16px on mobile; 52x16 country trigger -> 44px minimum.
- **#12 step scrolling** + **#16 double-submit** (`da62e96`) — the six-step form
  never scrolled (heading and Next button 1003px apart in an 812px viewport),
  and two of four lead forms had no in-flight guard.

OPEN — owner action, cannot be done from the repo:
- **#13 Google Maps key** — unrestricted, billable from any origin, and loads
  pre-consent in EU locales.

METHOD NOTE for whoever verifies this next: two traps cost real time here.
(1) .env sets APP_ENVIRONMENT=development and the locale layout renders
<StructuredData> only when !isDev, so a local run emits NO Organization/WebSite
JSON-LD — grepping it for a schema value returns 0 whether or not your change
worked. Run with APP_ENVIRONMENT=production. (2) The phone field is lazy-loaded,
so its classes never appear in server HTML; check the served CSS bundle or the
hydrated DOM, not the HTML source.

Everything else below is open.

---

**MACRO.CARE — ENGINEERING AUDIT, RANKED BY EXPECTED LOST LEADS**
Read-only audit. 34 raw findings → 27 after merges. Severities below are the **verifier-corrected** ones (median of three independent verifiers), not the finder's claim; where a claim was downgraded I say so and why. Two live checks were re-run today and still reproduce (AI-crawler 403s, air-ambulance 500s).

---

## TIER 1 — Losing leads right now, fix this week

### 1. Cloudflare 403s every AI crawler while robots.txt invites them in — P0
**Statement:** The entire AI-search acquisition channel is switched off at the edge, including the purpose-built `/llms.txt`.

**Evidence (re-verified today):** `curl -A "<ua>" https://macro.care/en/destinations/luxor/mri-scan` → GPTBot **403**, OAI-SearchBot **403**, ClaudeBot **403**, PerplexityBot **403**; Googlebot **200**. `curl -A "GPTBot/1.2" https://macro.care/llms.txt` → **403**. Body is Cloudflare's 25-byte `Your request was blocked.` (`server: cloudflare`). It is a targeted UA rule, not a bot wall: `curl/8.0`, no-UA, `SomeRandomBot/1.0`, YandexBot and facebookexternalhit all return 200. Meanwhile `/robots.txt` publishes explicit `Allow: /` blocks for GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-SearchBot, Claude-User, anthropic-ai, PerplexityBot and Applebot-Extended.

**Why it ranks first:** the stated funnel begins at "organic/AI search". ChatGPT Search, ChatGPT browsing, Claude citations, Perplexity and Meta AI cannot fetch a single URL. The whole llms.txt / AISummary / FAQ-schema investment returns zero while this rule is on. It is also a public contradiction of your own robots policy.

**Fix:** Cloudflare dashboard → Security → Bots → **AI Scrapers and Crawlers**: disable, or add a skip rule for the retrieval agents that actually drive citations (OAI-SearchBot, ChatGPT-User, Claude-SearchBot, Claude-User, PerplexityBot, Applebot-Extended). If blocking training-only crawlers (GPTBot, ClaudeBot, Bytespider, Amazonbot) is deliberate, stop advertising `Allow: /` for them in robots.txt. Re-verify with the UA matrix: every agent robots.txt allows must return 200. **No code change, no deploy.**

---

### 2. Pasted / autofilled non-Egyptian phone numbers permanently disable every submit button — P0
**Statement:** A phone number entered in one shot (paste, keyboard autofill, password manager) for any country other than Egypt leaves the form's submit button dead, with no error text, on every lead form on the site.

**Evidence:** Live on `https://macro.care/en`, driving the real field with a single `input` event: `+201066042282` (Egypt) → Next `disabled:false`; `+966501234567` and `+905321234567` → field renders correctly formatted, Next stays `disabled:true`; one further keystroke (append+delete a digit) → `disabled:false`.
Root cause — `src/Components/CountryCodeTel/CountryCodeInputClient.jsx`: `handleChange` (:79) latches validity via `isValidForCountry(value, selectedCountry)`; `isValidForCountry` (:37) returns false when `parsed.country !== selectedCountry`; `selectedCountry` starts at `DEFAULT_COUNTRY = 'EG'` (:28) and is corrected afterwards by the effect at :65-74, which calls `setSelectedCountry` but **never re-runs validation** — `setIsValidPhoneNumber` is only called from `handleChange` (:80) and `handleCountryChange` (:132, and that one validates the stale `phoneNumber` prop at :131).
Every lead form gates submit on that flag: `Contact.jsx:265,382`; `Home/RequestQuotationForm/RequestQuotationForm.jsx:343`; `Partners/PartnerDetails/BookNow/BookNow.jsx:84,441`; `LeadCapture/LeadCaptureModal.jsx:72`; `join-as-partner/pricing/ContactFormModal.jsx:110`; `Advisory/AdvisoryInquiryForm.jsx:71`.
The same equality test also permanently blocks valid numbers where the parsed country differs from the flag within one calling code — confirmed against the installed library: `+14165551234` with US → parses CA → invalid; `+77012345678` with RU → KZ → invalid; `+441534123456` with GB → JE → invalid.

**Impact:** ~90% mobile, nine locales, mostly non-Egyptian numbers, and mobile phone fields are routinely filled in one shot. The visitor sees a correctly formatted number, a dead button, and no explanation. Silent total loss of the submission, concentrated in exactly the non-Egypt growth markets.

**Fix:** derive validity from the current `(value, selectedCountry)` pair — recompute in an effect keyed on both, or compute during render — so a country correction re-validates. And drop the `parsed.country === selectedCountry` requirement in `isValidForCountry`; `parsed.isValid() || parsed.isPossible()` is the real test, and the equality check is what breaks CA/KZ/JE.

---

### 3. Partner names render blank in 7 locales — treatment pages *and* the quotation form's provider step — P1
**Merged:** two findings, one root cause — partner-scoped `deep[...][translations]` filters omit the `,en-US` fallback that the top-level filter on the same line has, and Directus holds **zero** partner translations outside en-US/ar-SA.

**Evidence:**
- `src/app/[locale]/treatments/[treatmentSlug]/diseases/[catalogSlug]/page.jsx:339` — `deep[partners][partners_id][translations][_filter][languages_code]=${lang}` (no `,en-US`), on the same line as the correct `deep[translations][_filter][languages_code][_in]=${lang},en-US`. Card renders `{doctorInHospitalDetail?.translations?.[0]?.name}` with no fallback — `src/Components/RelatedPartners/DoctorInHospitalCard/DoctorInHospitalCard.jsx:27`.
- `src/Components/RequestQuotation/ProviderStep.jsx:147` — same omission; the field list also omits `translations.languages_code`. Renders `{provider?.translations?.[0]?.name}` at :117; the empty-state at :133 fires only on an empty array, not on empty names.
- Directus, no auth: `filter[translations][languages_code][_eq]=fr-FR` → `filter_count 0` (same for tr/ru/pl/it/de/es); ar-SA 297, en-US 296.
- Live counts of `<h4>` text inside provider cards: `ar total-knee-replacement` cards=40 empty=0; **`tr` / `de` / `ru` cards=40 empty=40**. Raw markup on `/fr/.../total-knee-replacement`: `<img alt="Doctor">` + empty `<h4>`, versus `alt="As-Salam International Hospital (New Cairo)"` on `/en/`.

**Impact:** the provider rail is what turns a treatment page into a Book/quote click, and step 4 of `/request-quotation` asks the visitor to pick from logo-only cards with blank titles. ~1,000 indexable URLs also lose all anchor text and image alt on their internal provider links. *Verifiers downgraded the finder's P0 to P1: the cards are still clickable and the step is completable, so it is severe degradation rather than a hard stop.*

**Fix:** append `,en-US` to the four partner-scoped deep filters on `page.jsx:339` and both on `ProviderStep.jsx:147`, add `translations.languages_code` to ProviderStep's field list, run results through `preferLocaleTranslation` before reading `[0]`, and give both card components a `|| slug` guard so a missing name can never render an empty heading again.

---

## TIER 2 — Real, measurable lead cost; fix this month

### 4. 234 of 240 blog posts have no crawlable internal link — P2
*(finder claimed P1; two of three verifiers downgraded — sitemap coverage exists, so this is crawl-priority loss, not invisibility)*

`curl -A '<Googlebot>' https://macro.care/en/blog` → 200; the server HTML contains **8** distinct `/en/blog*` hrefs (7 posts + the index) against body text "240 Articles" and a pager reading `1 2 3 … 40`. Pager markup: `<a rel="next" role="button" tabindex="0" aria-label="Page 2">2</a>` — **no href on any control**; `page` never appears in any href. Root cause: `src/Components/Pagination/Pagination.jsx:15-32` hands ReactPaginate only `pageCount`/`onPageChange`/`forcePage` — no `hrefBuilder`. No other entry point: homepage HTML has 0 `/en/blog/<slug>` links; a post links to 4 related posts from the same latest-6 set. Same pattern on `/en/partners` (12 hrefs + 3 href-less pager controls vs 295 sitemap URLs) and `/en/destinations` (12 + 2).

**Fix:** render pager controls as real `<Link href="/[locale]/blog?page=N">` anchors that server-render that slice (keep the client interception for feel), emit `rel="next"/"prev"` on the real anchors, and apply the same to partners and destinations. Verify: grep page-2 HTML for six distinct post hrefs.

### 5. Phone field is the worst-ergonomics control on the site — two defects, one component — P2
**Merged** — both in `src/Components/CountryCodeTel/`, both on the field that gates every lead.

- **iOS zoom:** `phoneFieldStyles.js:6` sets the container to `text-sm`; `.PhoneInputInput` (:10-11) inherits it. Measured on prod Chrome at 360×640: `/en/request-quotation` phone input `fs:"14px"`; inside LeadCaptureModal the other three inputs are `16px` and the phone field alone is `14px`. Below 16px, iOS Safari auto-zooms on focus — so the form is calm until the visitor reaches the field that matters, then the page jumps and the submit button is pushed off-screen. **Note:** verifiers found the finder's primary fix ineffective — `text-sm` on the container is not what wins the cascade. Use the descendant variant: `[&_.PhoneInputInput]:text-base sm:[&_.PhoneInputInput]:text-sm`, and confirm the computed value in the browser, not in the class string. Also `CountrySelectWithFlagsDropdown.jsx:203` (dropdown search input).
- **16px-tall tap target:** `CountrySelectWithFlagsDropdown.jsx:147` gives the trigger `h-full`, which resolves against the content-sized `div.relative.inline-flex` at :141-143, collapsing to the flag's `w-6 h-4` (:158). Measured `{btn:{w:52,h:16}}` inside a correct 48px (`h-12`) field, on the homepage form, `/en/request-quotation` and partner pages. Most visitors must change the dialling country before the number validates (see #2), so this is the control standing between them and every submission. Fix: `self-stretch` on the wrapper and an explicit `h-11 -my-1` / `min-h-[44px]` on the trigger — no visual change.

### 6. Consent banner buries the sticky Book CTA and the WhatsApp button on partner pages — P2
`ConsentGate.jsx:122` (`fixed inset-x-0 bottom-0 z-[10000]`) and `:143` (`flex flex-col sm:flex-row`, so buttons stack under 640px). Measured at 360×640 on `/en/partners/57357-childrens-cancer-hospital`, first visit: banner `{top:332, h:308}` — 48% of the viewport; sticky CTA bar `{z:40, top:565, h:75}`; WhatsApp FAB `bottom-[164px] z-[9999]`, both beneath z-10000. `document.elementsFromPoint(180,600)` at the centre of the Book bar returns `[{BUTTON,"Decline"}, …, {BUTTON,"Book"}]` — Decline is the hit target. Dismissal is only via the two buttons or Escape, so a visitor who scrolls past without deciding has a dead CTA for the session. 308px is text-driven; tr/de/ru/pl will be taller.
**Fix:** keep buttons on one row at all widths (`flex-row` + `flex-1`), trim the mobile body copy to one line with detail behind the privacy link, cap with a `max-h`, and either raise the CTA bar above the banner or offset it by the banner height while showing.

### 7. Partners directory silently flips to English names the moment an Arabic visitor engages — P2
`src/Components/Partners/MainComponent/MainComponent.jsx:150` selects `translations.name,translations.brief` but **not** `translations.languages_code` (every nested relation on that same line does select it). Line 167 then calls `preferLocaleTranslation(p.translations, lang)`, whose comparator tests `a?.languages_code === langCode` — absent field ⇒ comparator always 0 ⇒ the sort is a no-op, despite the comment at :164-165 asserting it works. The SSR first page is correct because `src/app/[locale]/partners/page.jsx:16` defines `PARTNERS_FIELDS` *with* `languages_code` (and its comment claims it's the "same field/filter shape the client uses"). Directus really does return en-US first: at `offset=12` with `_in=ar-SA,en-US`, 2 of 3 rows came back `languages_code:"en-US"` ahead of the ar-SA row.
**Impact:** page 1 is Arabic; searching, filtering by city/specialty, or clicking page 2 flips the grid to English — at the highest-intent moment on the main browse-to-provider path.
**Fix:** add `translations.languages_code` at `MainComponent.jsx:150`; better, export `PARTNERS_FIELDS` from one module and import it in both places.

### 8. Homepage `<meta description>` is hardcoded English in 7 of 9 locales — P2
**Merged** — reported twice (seo-indexability + i18n-rtl); one line, one fix.
`src/app/[locale]/page.jsx:36` — `description: isArabic ? seo.description || '<arabic>' : 'Macrocare revolutionizes medical tourism by providing affordable, comprehensive healthcare services worldwide.'`. Live: `/tr` has a Turkish `<title>`, a Turkish `og:description` (`Macrocare, dünya çapında uygun fiyatlı…`) and an **English** `<meta description>`; identical split on ru, pl, it, fr, de, es. `og:description` comes from the same `seo` object on the same request, so the translated string is demonstrably in memory — this is a regression, not missing content. `locales/de.json Meta.siteDescription` is also translated and being overridden.
**Impact:** the SERP snippet on the single highest-authority page in 7 markets is in the wrong language beside a correct title. *All six verifier passes put this at P2, not P1 — Google frequently rewrites descriptions, so the loss is CTR, not ranking.*
**Fix:** `description: seo.description || (await getTranslations('Meta'))('siteDescription')`. Delete the `isArabic` branch.

### 9. Entity fallback description is English on ~750 specialty and city URLs — P2
`utils/Seo.js:488-492` — `entityDescription = entityName ? (isArabic ? '<ar template>' : \`${entityName} — top hospitals, specialist doctors and treatment options with Macrocare. Get your free quotation.\`) : null`. Live: de → `Bauchchirurgie — top hospitals, specialist doctors…`; ru → `Абдоминальная хирургия — top hospitals…`; all seven city pages → `Istanbul — top hospitals…`. All carry `index, follow`. The destination×treatment pages build their own copy and are fully localized (`fr → Comparez 1 prestataire vérifié pour IRM…`), proving the pattern.
**Fix:** move the template into the next-intl SEO namespace as a parameterised key (`SEO.entityFallbackDescription` with `{entity}`) and resolve via `getTranslations` instead of the `isArabic` ternary. Same shape as #8 — do them together.

### 10. Name validation rejects real names, including the iOS smart apostrophe — P2
The regex `/^[\p{L}\s'-]+$/u` is copy-pasted into six files: `Contact.jsx:74`, `Home/RequestQuotationForm/RequestQuotationForm.jsx:109`, `BookNow/BookNow.jsx:72`, `RequestQuotation/PersonalInfoStep.jsx:49`, `join-as-partner/pricing/ContactFormModal.jsx:52`, and (missed by the finder) `RequestJoinPartner/contactPersonInfo.jsx:118`. Run in node: `O'Brien` true, **`O’Brien` false**, `Anne-Marie` true, **`Jean‑Luc` (U+2011) false**, **`محمّد` false** (tashkeel is `\p{M}`, not `\p{L}`), **`Mohamed A. Ali` false**. iOS/macOS smart punctuation substitutes U+2019 by default and none of these fields disable autocorrect. Failure surfaces as "Only letters are allowed" and keeps Next disabled (`Contact.jsx:326`, `RequestQuotationForm.jsx:268`) — blocking step 2, before any contact detail is captured.
**Fix:** normalise before testing (U+2019/U+02BC → `'`, U+2010/U+2011 → `-`, NFC) and widen to `/^[\p{L}\p{M}\s'’.\-]+$/u`. Extract one shared helper instead of six copies; treat name shape as a warning, not a gate — the server already bounds length.

### 11. A transient Directus failure is cached as a legitimate empty result — P2
**Merged: three findings, one root cause** — the `catch` sits *inside* the `unstable_cache` callback, so an error is written to cache as a valid answer and replayed for the whole window.

| Site | Swallowed into | Window | Consequence |
|---|---|---|---|
| `src/utils/entityTreatments.js:93-96` (in `getPartnerTreatments` :103-107, `getDestinationTreatments` :114-123, `getCategoryTreatments` :141-155) | `{items:[], total:0, minPriceBase:null}` | 1h | priced treatments rail — the strongest conversion element on partner/destination pages — plus the "starting from <price>" FAQ and its FAQPage JSON-LD, gone |
| `src/app/[locale]/destinations/[destinationId]/page.jsx:378-392` | `0` | **6h** | provider-count FAQ item and its JSON-LD entry dropped (`entityFaq.js:123` gates on `> 0`) |
| `utils/Seo.js:46-66` | `{}` | 1h | generic title/description SSR'd to Google and social scrapers on `/blog`, `/partners`, `/treatments`, `/destinations` (13 call sites) |

The codebase already states the correct rule elsewhere and follows it: `src/utils/specialtiesPages.js:224-233` — *"Do NOT swallow this into []. The empty array is cached for the full revalidate window"* — and `advisoryExperts.js:47-53`. The destination page's own header comments (:36-55) explain that its sibling fetchers were changed to throw for exactly this reason; `getProviderCount` was left behind.
**Fix (one pattern, three places):** re-throw from the catch, or move the try/catch outside the cache wrapper, and catch at the call site. Return the empty shape only when the query genuinely succeeded and returned nothing. For `getSeo`, distinguish "no `pages_seo` row" (return `{}`) from transport/5xx (throw). *`getSeo` and the provider count were rated P3; `entityTreatments` P2 — I merge them because one fix closes all three and the pattern will keep recurring otherwise.*

### 12. Six-step quotation form doesn't scroll to top on step change — P2
No `window.scrollTo`/`scrollIntoView` anywhere in the flow: `grep -rn "scroll" src/Components/RequestQuotation/*.jsx` returns only two `overflow-y-auto` hits; `RequestQuotationMainPage.jsx:154-160` advances with `setCurrentStep(...)` and nothing else. Measured at 360×640 on step 1: `{vh:640, indicatorDocY:403, nextDocY:1198}` — Next is 795px below the step indicator. Tapping it swaps content in place with the visitor still ~800px down the new step, heading and indicator off-screen above. On mobile that reads as "the button did nothing."
**Fix:** `useEffect` keyed on `currentStep` → `scrollIntoView({block:'start'})` on a ref at the step container, so back-navigation gets it too.

### 13. Google Maps: unrestricted public key + no consent gate — P2 each
Same component, two independent risks.
- **Key:** embedded by `GoogleMapComponent.jsx:20` and `RequestJoinPartner/MapPicker.jsx:42` via `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY`; extracted from prod chunk `/_next/static/chunks/0_7mpaomfomt8.js`. Off-origin from a laptop: Geocoding → **200** with full JSON; Static Maps → **200**, 6862-byte PNG; spoofed `Referer: https://evil.example.com/` → still **200**. No referrer restriction, no API restriction. Anyone can bill Geocoding/Static Maps/Places to the project, and Google auto-suspends abused keys — which breaks the map on every partner and doctor page with no deploy on your side. **Fix (Google Cloud config, not code):** restrict to referrers `macro.care/*`, `www.macro.care/*` and to the Maps JavaScript API only, then rotate. *Finder said P1; downgraded to P2 — cost/availability risk, not a lead-path break.*
- **Consent:** `ConsentGate.jsx` gates only GA4 and Clarity. `<LoadScript>` at `GoogleMapComponent.jsx:20` renders unconditionally, mounted at `HospitalContent.jsx:138` and `Doctors/Doctor.jsx:195`. A verifier reproduced the request to `maps.googleapis.com` on `/de/partners/…` with `mc_analytics_consent=denied` explicitly set. That discloses IP to Google, pre-consent, in five EU-market locales, on a medical site whose root layout removed a Google Fonts link for exactly this reason. **Fix:** render the map only after consent, with a click-to-load placeholder; reuse `readConsent()`/`CONSENT_GRANTED`.

### 14. Organization `sameAs` points at social accounts you don't own — P2
`utils/Seo.js:130-135` and `src/app/llms.txt/route.js:117-120` both list `facebook.com/macrocare`, `twitter.com/MacrocareApp`, `instagram.com/macrocare`, `linkedin.com/company/macrocare`; `utils/Seo.js:545-546` sets twitter creator/site to `@MacrocareApp`. The footer uses different, real accounts — `Footer.jsx:72` `facebook.com/macro.care.official`, `:76` `instagram.com/macro.care.official/`, `:84` `linkedin.com/company/macro.care/`, `:88` `x.com/Macro_care`. Live with a browser UA: `twitter.com/MacrocareApp` → **404** (1 redirect, terminates at x.com); footer's `x.com/Macro_care` → 200, `linkedin.com/company/macro.care/` → 200. The bad block is emitted on every page and repeated to AI crawlers in llms.txt.
**Fix:** export one social-links array from a shared module, consume it in `Footer.jsx`, `Seo.js:130-135` and `llms.txt/route.js:117-120`; set twitter site/creator to `@Macro_care`; add TikTok and YouTube (in the footer, absent from sameAs); confirm every sameAs returns 200.

---

## TIER 3 — Confirmed, low lead cost; batch into a cleanup pass

**15. Seven sitemap URLs return a deterministic 500 — P3** *(finder said P2; downgraded — 7 URLs).* Re-verified today: `/{tr,ru,pl,it,fr,de,es}/treatments/medical-assistance-services/diseases/air-ambulance-and-medevac` → **500**; en/ar → 200. One verifier reproduced 15 consecutive times. All 9 variants are in `sitemap.xml`. Not a route-wide problem: 120 random `/diseases/` URLs in those locales returned 119×200. Air ambulance is an urgent, high-value query. Reproduce locally and read the stack — likely the `permanentRedirect` category-slug mismatch (~:105) resolving a different `category.slug` per locale, or an unguarded `translations[0]`. Add the URL to `scripts/smoke.mjs`. *(A 200-URL concurrent sample also produced two intermittent 500s on `/ar/destinations/…` that passed on retry; a repeat run was clean — noise, not systemic.)*

**16. Duplicate `inbox` rows — three independent gaps, one ops cost — P3**
Not one root cause, but one symptom: each extra row is an extra ops email and an extra call to the patient (`BookNow.jsx:24-31` says so explicitly).
- `src/utils/useAbandonedLead.js:58` fires the partial beacon on `visibilitychange`→hidden and `pagehide`, gated only by `shouldSendPartial` (`abandonedLead.js:17`). The hook's own comments (:24-26, :48-49) promise "a visitor who comes back and finishes UPDATES that lead" via "the dedupe path" — **that path does not exist**: `grep -rn "hasPartial|dedupe|clearPartial" src` finds only `RequestQuotationMainPage.jsx:19,488`, and the final submit (:472-478) unconditionally POSTs a new item, with `clearPartial()` at :488 merely clearing the flag. Backgrounding the tab mid-form — normal mobile behaviour — then finishing produces two rows.
- `RequestQuotationForm.jsx:116` (`handleSubmit`, ~15% of leads per its own comment) has **no** in-flight guard; the disabled expression at :343 is purely field-derived and fields only clear inside `.then()`. `Contact.jsx:98` and `BookNow.jsx:140` both have the guard.
- `RequestQuotation/StepContainer.jsx:15` defaults `btnDisabled = false`; no component under `RequestQuotation/` ever passes it, so the final Send stays live through `uploadFiles` + POST (`RequestQuotationMainPage.jsx:164-200`) — extra taps re-upload files against the 12/min limit in `src/app/api/files/route.js:24`.
**Fix:** add the standard `isSubmitting` guard to the hero form and thread one down to `StepContainer.btnDisabled` (swap the label to the existing `SubmittingYourInformation`); for the partial lead, either send a stable client-generated dedupe key on both writes or correct the comments so duplication is a chosen behaviour rather than a documented guarantee that isn't implemented.

**17. noindexed locale variants still emit canonical + 10 hreflang entries — P3** *(finder said P2; two verifiers downgraded — the impact arithmetic was overstated).* `partners/[slug]/page.jsx:80-84` sets `robots {index:false}` then spreads `seo.alternates`, preserving `languages`; same at `blog/[slug]/page.jsx:40` and `destinations/[destinationId]/page.jsx:90`. The repo states the opposite rule for itself at `request-join-partner/layout.jsx:14-15` and `utils/Seo.js:28`, and `src/utils/thinContent.js:44-48` does it right (`delete seo.alternates`). Live: `/fr/partners/57357-…` → `noindex, follow` + canonical to `/en/…` + 10 hreflang entries. **Fix:** follow the `thinContent.js` pattern in all three files; separately, filter the `/en` originals' `languages` map down to locales that actually have a CMS translation.

**18. Country names render in English on destination cards in 7 locales — P3.** `DestinationsSlider.jsx:62`, `Home.jsx:620` (badge at :647), `DestinationCard.jsx:63` and the flag `alt` at :47 all read `country.translations[0].name`. Live `/de`: badges `Egypt`, `Saudi Arabia`, `United Arab Emirates` next to correctly German city names (`Kairo`, `Dschidda`, `Gizeh`) — the embedded payload shows the city has a `de-DE` translation and the country has only `en-US`. `/ar` is fine. A locale-aware resolver already ships unused: `src/utils/country/config.js:246-257 countryName(code, locale)` via `Intl.DisplayNames`, already exposed as `localizedCountryName` at `src/Context/CountryContext.js:115`. **Fix:** use it for badge and alt, or populate the `countries` translations.

**19. Contact form silently requires a free-text message — P3** *(one verifier called it not-a-bug — arguably intended).* `Contact.jsx:382` — `disabled={medicalComplain === '' || !!emailError || isSubmitting}`, while the field at :376 has no required marker, no `required`, and no error text (unlike the email field above it at :360-373). A visitor who has already given name and phone finds Send inert with no explanation, and that data is discarded. `leadValidation.js:109-114` shows the server accepts name+phone alone. **Fix:** either mark it required with visible validation, or drop it from the gate.

**20. Untranslated accessible names — P3.** `CurrencySwitcher.jsx:23` `<span className="sr-only">Currency</span>` and `:28` `aria-label="Display currency"`, rendered on 6,783 `/destinations/` URLs including Arabic (confirmed live on `/ar/destinations/ajman/acl-reconstruction-surgery`). Plus `Home.jsx:686` `Go to page {n}`, `Home.jsx:836` `Go to slide {n}`, `Navbar.jsx:421` `Open menu`/`Close menu` — the last is the only route into navigation on ~90% of sessions, and `Navbar.jsx:437` shows the intent was known (an `isRTL ? 'إغلاق القائمة' : 'Close menu'` ternary that still gives English to the other seven locales). **Fix:** locale keys for all of them; replace the `isRTL` ternary with the same key.

**21. WhatsApp hint tooltip swallows taps for ~5s per navigation — P3** *(finder said P2; all three verifiers downgraded).* `FloatedWhatsapp.jsx:19-28` sets `showHint` for 5000ms with `[pathname]` as the dep, so it re-arms on every client navigation; `:79` applies `pointer-events-none` **only in the hidden branch**. Measured after reloading `/en/treatments`: `{pe:"auto", box:{t:420,b:484,l:85,r:344}}` and `elementFromPoint` at its centre returns the tooltip, over the sticky search container, at z-9999. **Fix:** apply `pointer-events-none` unconditionally; show once per session rather than per pathname.

**22. Mobile menu toggle is 32×32 — P3** *(all three verifiers downgraded from P2).* `Navbar.jsx:421-422` — `p-1` + `h-6 w-6` icon; measured `{w:32,h:32}` at 375×812 and 360×640. Neighbours are 36×36 and 106×34, all sub-44px. **Fix:** `p-2.5` or `min-w-11 min-h-11 inline-flex items-center justify-center`, and the same minimum for the theme and language buttons.

**23. Dead duplicate-content guard on treatment-detail pages — P3.** `treatments/[treatmentSlug]/diseases/[catalogSlug]/page.jsx:67` tests `locale === 'ar' && !catalogDetails?.translations?.length`, but the query at :339 requests `_in=${lang},en-US`, so `translations` is never empty and the branch can never fire — and it ignores the other 7 locales. The three sibling detail pages were fixed and say why: `destinations/[destinationId]/page.jsx:91-93` uses `translations.some(tr => tr?.languages_code === wantedLang)` with the comment *"(Checks the row's languages_code, since the en-US fallback now always makes translations non-empty.)"*; same at `partners/[slug]/page.jsx:315-317` and `treatments/[treatmentSlug]/page.jsx:53-55`. Scope today: 3 of 147 categorised catalog items × 7 locales = 21 URLs, growing with every untranslated addition. **Fix:** copy the sibling condition.

**24. Security hardening, no confirmed exploit — P3.**
- **No HSTS** on any response: `curl -sS -D- https://macro.care/en | grep -ic strict-transport-security` → 0 (also `/`, `/en/contact-us`, `/sitemap.xml`, `/robots.txt`). http→https 301 exists; `next.config.mjs headers()` sets frame-ancestors CSP, X-Content-Type-Options, Referrer-Policy, Permissions-Policy but no HSTS; Cloudflare isn't adding it. Enable at the edge (SSL/TLS → Edge Certificates → HSTS).
- **CSP is frame-ancestors only** (`next.config.mjs:16`, applied at :190-192; verified live as the entire header). Raw CMS HTML goes through `dangerouslySetInnerHTML` at `UI/HtmlContentRenderer.jsx:103`, but it is DOMPurify-sanitized at :70 and no unsanitized attacker-controlled sink was found — this is defence-in-depth only. Add `default-src 'self'` + explicit `script-src` (nonce-based ideally), Report-Only first to catch the inline theme script at `layout.js:107`.
- **Anonymous Directus read on `inbox` metadata:** `curl "https://dashboard.macro.care/items/inbox?aggregate[count]=*"` → 200 `{"count":"2066"}` (2065 in an earlier run — it's a live, pollable lead counter), and `?limit=1&fields=*` returns row `id`s. **All PII fields are correctly locked** (first_name, last_name, email, phone_number, message, status, source_url, utm, locale each 403), and bookings/medical_records/directus_users/channels are 403 at collection level. No PII leak; a business metric is public. **I have no admin token, so treat this as a pointer to check, not a confirmed misconfiguration of intent** — the site only ever POSTs to `inbox` via the privileged server token in `src/app/api/inbox/route.js`, so anonymous read can likely be revoked outright.

---

## DO THESE FIRST

1. **Turn off the Cloudflare AI-crawler block** (or align robots.txt with it). Dashboard toggle, zero deploy risk, restores the entire AI-search channel. **Today.**
2. **Fix the phone-validation latch** (`CountryCodeInputClient.jsx` :37 and :65-74). One component, unblocks submission on every form for every non-Egyptian number. **Today.**
3. **Add `,en-US` to the partner-scoped deep filters** (`…/diseases/[catalogSlug]/page.jsx:339`, `ProviderStep.jsx:147`) and `translations.languages_code` to `MainComponent.jsx:150`. Three lines; restores provider names across 7 locales and stops the Arabic directory flipping to English.
4. **Ship the phone-field mobile fixes** (`[&_.PhoneInputInput]:text-base`, `self-stretch` + `min-h-[44px]` on the country trigger) in the same PR as #2 — verify the computed font-size in a browser, not the class string.
5. **Compact the consent banner and un-bury the Book CTA** — one CSS change on the partner-page conversion path.
6. **Restrict and rotate the Google Maps key** in Google Cloud Console. Console-only, no deploy, removes an open billing liability.
7. **Give the blog/partners/destinations pagers real hrefs** — unlocks ~230 blog posts for crawling in all 9 locales at once.
8. Then batch the two SEO description fixes (#8, #9), the cache-swallow pattern (#11), and the name regex (#10) into one hardening PR.

**Run `SMOKE_START=1 node scripts/smoke.mjs` after each of these** — items 2, 3 and 7 touch page-level code, and per `CLAUDE.md` a green build and green tests both pass on a render-time error that 500s every page. Add the air-ambulance URL (#15) to the smoke list while you're in there.
