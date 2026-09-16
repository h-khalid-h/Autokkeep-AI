# Macrocare — SEO + AEO review

_Run 2026-08-03 against the live codebase and live Directus. Everything marked ✅ is fixed,
pushed to `main`, and deployed. Everything under "Left for you" needs a decision or CMS work._

---

## Fixed and shipped

### Content that search engines and LLMs literally could not see

**Two thirds of every treatment page's medical copy was missing from the HTML.** ✅
The tab widget unmounted the inactive tabs, so `symptoms_and_causes` and
`diagnosis_and_treatment` — the deepest medical content on the site — never appeared in the
server-rendered markup. Only the overview tab did. All three panels now render, with the
inactive ones hidden via the `hidden` attribute. Rebuilt as a real ARIA tabs widget along the
way (roving tabindex, arrow keys mirrored for RTL, empty tabs dropped).

**Four page types had no `<h1>` at all** ✅ — destination detail (the money page for each
city), blog listing, FAQ, terms & conditions. **Seven had no `<main>`.** Every page type now
has exactly one h1 and one main landmark; verified by re-crawling all 18.

### Claims that were not true

**A medical review that never happened.** ✅ `MedicalWebPage` asserted
`reviewedBy: "Macrocare Medical Review Board/Team"` with `lastReviewed` stamped to the current
date on *every render*, and `llms.txt` repeated the claim in prose for AI crawlers. On YMYL
medical content these are exactly the trust signals search and answer engines weigh. Removed
from both. They can come back when a named reviewer and a real date live in the CMS.

**Every treatment was declared non-invasive.** ✅ `MedicalProcedure` hardcoded
`procedureType: NoninvasiveProcedure` for all 165 treatments — bariatric, cancer and cardiac
surgery included — fed the *category* name ("Advanced Surgery") into `bodyLocation`, which is
an anatomical field, and named Macrocare its own `recognizingAuthority`. All removed.

### Things that were quietly pointing the wrong way

**Every non-English page declared itself English.** ✅ `inLanguage` was
`locale === 'ar' ? 'ar' : 'en'` in four schema generators, so `/de`, `/fr`, `/tr`, `/ru`,
`/pl`, `/it` and `/es` all shipped `inLanguage: "en"`, contradicting their own `lang`
attribute and hreflang. *Confirmed live on production before changing it.*

**The sitelinks search box pointed at a parameter the site ignores.** ✅ The `SearchAction`
advertised `?q=`, but the treatments page reads `?search=`. Google's search box would have
landed on an unfiltered list. *Also confirmed live on production.*

**Treatment × destination shipped English structured data in all 9 languages** ✅ — its schema
name and description were built from hardcoded `"${treatment} in ${city}"`.

### Thin content

19 of 165 published treatments are placeholder rows whose every text field just repeats the
item name (`"Chat"` / `"Chat"` / `"Chat"`). They were indexable and sitemapped, and each one
also multiplied into ~20 near-identical treatment×destination pages.

✅ They're now noindexed and dropped from both sitemap paths, by a **dynamic rule, not a slug
list** — a page starts indexing itself again the moment real copy is written. The 500-character
threshold comes from the data: the 19 offenders sit at 10–36 unique characters and the next
page up is 1,087. Duplicate fields count once, so repetition can't fake it (20 rows copy
symptoms verbatim into diagnosis).

### New surface for answer engines

**Real prices are now machine-readable.** ✅ A `Service` + `AggregateOffer` node carries the
actual `partners_catalog` price range and offer count on treatment pages and per-city pages
(the latter with `areaServed`). Deliberately *not* attached to `MedicalProcedure`, which
schema.org gives no `offers` property — that would be invalid markup, not a rich result.
Quoted in USD, the currency prices are stored in, never the visitor's display currency, which
is an indicative FX conversion.

**The pages that answer "how much does X cost in Y" now say so in a sentence.** ✅ The AI
summary block previously ran only on listing and static pages. It now runs on the treatment
page and the treatment×destination page, stating procedure, city, real provider count, real
destination count and the real starting price, with the treatment-only caveat spelled out —
in all 9 locales, each with a no-price variant so a page with no price makes no price claim.

**`llms.txt` rewritten for accuracy** ✅ — dropped the fabricated review board, added a "How to
Quote Our Prices" section (treatment-only, real lowest price, USD, confirmed on quotation),
added the URL patterns and the seven missing language home pages, and fixed stale facts
("next-intl (en, ar)" → nine locales; "Next.js 14+, TypeScript" → neither).

**AI crawler allowlist modernised** ✅ — `robots.txt` named only the legacy `anthropic-ai`
token. Added ClaudeBot, Claude-SearchBot, Claude-User, OAI-SearchBot and Applebot-Extended.

### Already in good shape (checked, no change needed)

- hreflang is generated from `routing.locales`, so all 9 locales plus `x-default` appear
  automatically on every page. Adding a language expands it everywhere for free.
- Organization/MedicalBusiness + WebSite/SearchAction sitewide, and Physician, Hospital, Place,
  BlogPosting, FAQPage, BreadcrumbList, MobileApplication on the right page types.
- Only two pages lack `generateMetadata`, and both are covered (one by its layout, one always
  404s).
- Empty `alt=""` on the homepage illustrations is correct — they're decorative.

---

## Left for you

**Populate the 19 placeholder treatments** (`chat`, `call`, `general`, `burns`, `accidents`,
`consultation`, `doctor-visit`, `flu-vaccine`, `heart-attack`, `home-nursing`, `intensive-care`,
`intoxication`, `lab-testing`, `macrocare-plus`, `medical-tourism`, `physiotherapy`,
`radiology-test`, `second-opinion`, `vitamin-drip`) — or unpublish the ones that aren't really
treatments. They noindex themselves until then; nothing to undo afterwards.

**Fix the 20 rows where `diagnosis_and_treatment` is a verbatim copy of `symptoms_and_causes`**
— including `bariatric-surgery-weight-loss`. The diagnosis tab currently shows the symptoms
text.

**Translate the catalog `description` fields.** Names are translated into all 9 locales, but
several treatments still fall back to English prose on non-English pages (e.g.
`bariatric-surgery-weight-loss` on `/de`).

**Populate `catalog.min_days`** — the field exists and is wired into the UI, but is empty, so
the duration chip never shows.

**Feature more hospitals** — only 1 hospital versus 16 doctors is featured on the website
channel, which is why the top-providers section falls back to filler.

**Restore the medical review signals properly, if you want them.** Add a reviewer name and a
review date to the CMS and the `reviewedBy`/`lastReviewed` markup can come back — legitimately
this time. It's a meaningful E-E-A-T gain on medical content.
