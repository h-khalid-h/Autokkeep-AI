# Production's frontend: design, copy, layout

**Measured 2026-09-10** against live macro.care, on the pages that actually earn.
Not a design opinion — every claim below is a number taken from the running site.

The cutover gate (`test/earning-urls.test.mjs`) deliberately asserts *nothing*
about design, copy or layout, on the grounds that "those should change — target
is meant to outperform, not clone." This is the survey that says what to
outperform, and what would be vandalism to touch.

---

## 1. The copy is the best thing on the site

This was the surprise. The prose on a top provider page is genuinely editorial
and specific — not template filler:

> …تولى منصب رئيس الجمعية المصرية لجراحة اليد عام 2017
> ("held the presidency of the Egyptian Hand Surgery Society in 2017")

> …مشاركته في علاج إصابة لاعب النادي الأهلي إمام عاشور
> ("his part in treating the Al Ahly player Imam Ashour's injury")

A named society, a named year, a named patient case. That is the kind of detail
that earns an entity-name search, and it cannot be regenerated — it was written
by someone who knew the subject.

**Depth, over the ten highest-earning provider pages:**

| page | visible chars | HTML bytes | bytes per char |
|---|---:|---:|---:|
| mohamed-alaa-el-din-habib | 19,394 | 358,401 | 18 |
| prof-dr-mostafa-wafik | 7,680 | 261,691 | 34 |
| global-medical-city | 6,201 | 391,666 | 63 |
| prof-dr-nabil-abdel-maksoud | 5,527 | 259,403 | 46 |
| shifa-specialized-hospital-al-shorouk | 5,216 | 313,979 | 60 |
| sheikh-zayed-specialized-hospital | 4,740 | 275,217 | 58 |
| el-ezaby-pharmacies | 4,155 | 303,429 | 73 |
| prof-dr-amr-abdel-aal | 4,057 | 254,897 | 62 |
| prof-dr-ashraf-moharram | 3,976 | 259,363 | 65 |
| international-hospital-for-urology-…-6-october | 3,823 | 244,344 | 63 |

Median **5,216 characters**. The floor is ~3,800, which is a real page, not a
stub. **This is the bar target Macrocare has to clear**, and the 33,843
published German OSM provider stubs carrying 0 prose and 0 images are nowhere
near it. Publishing those beside these would lower the average quality of the
estate, which is the argument for the evidence rule.

### Three copy patterns worth keeping verbatim

1. **The FAQ answers the four questions a visitor actually has** — where is
   this provider, what do they offer and from what price, which specialties,
   how do I book — and it is *derived*, so it exists on every provider rather
   than only the curated ones. Target already derives two of the four; it
   should derive all four.
2. **Price honesty.** "كل سعر يأتي من المزوّد مباشرةً وليس تقديرًا" — every
   price comes from the provider directly and is not an estimate — plus
   "travel and accommodation are estimated separately". That sentence is worth
   more than a lower number would be.
3. **A privacy reassurance sits beside the enquiry form.** Someone understood
   that a medical enquiry is a disclosure.

### Where the copy is marked up wrong

**A correction first, because I got this wrong in the first draft.** I wrote
that the `h1` concatenates four facts — name, specialty, academic title and
city. It does not. The `h1` is exactly `أ.د أشرف محرم`, the name and nothing
else, which is the right thing for a page that ranks on an entity-name search.
The error came from stripping tags to read the text, which lumped the following
`<p>` siblings into the heading; a browser measurement I took the same day said
`h1 = 195×36px, "أ.د أشرف محرم"` and I did not reconcile the two instruments.
**Production's `h1` is correct and target should copy it.**

What is genuinely wrong, verified against the exact element outline:

- **The `h2` immediately repeats the `h1` verbatim** — both are
  `أ.د أشرف محرم`.
- **Heading levels skip twice.** `h1 → h3` at the top (a hospital name jumps a
  level before the first `h2` has appeared), and `h2 → h4` in the footer.
- **A form field label is an `<h3>`**: "ادخل رقم الهاتف" (enter your phone
  number) sits in the outline as a section of the page, directly under the FAQ
  heading — so a screen reader announces the enquiry form's first field as a
  peer of "Frequently asked questions".

None of these change a word of the prose, and none touches the `h1`. All are
free to fix.

---

## 2. Layout: correct on desktop, upside-down on mobile

**Desktop (1440×900)** — the `h1` lands at 231px, the photo at 211px, the
booking CTA at 493px. Document height 5,121px. This is fine.

**Mobile (375×812)** — the `h1` lands at **574px, 71% of the way down the first
screen**, because a portrait photograph owns the entire viewport above it.
Document height 8,387px.

That inversion matters more than it looks. The measured funnel says a visitor
arrives from a Google search **for the doctor's own name** and lands directly on
this page. The first thing they need is confirmation they found the right
person. On mobile that confirmation is the last thing on the screen, under a
photo they did not search for.

**Patterns worth keeping:** the sticky in-page nav (Book / Summary / About /
Procedures / Gallery), and three contact affordances always reachable —
a floating WhatsApp button, a phone number, an email.

### The enquiry form asks for a phone number first

Three steps, in this order: **phone number → name → message.** On a medical
page, from a visitor who arrived thirty seconds ago, that is the
highest-friction possible opening — the most personal field, before the visitor
has said what they want or seen anything given in return. The privacy
reassurance next to it says the team felt the problem. Reversing the order
costs nothing and is the single clearest conversion experiment for target.

---

## 3. Weight, and where it goes

| page | TTFB | total | HTML |
|---|---:|---:|---:|
| /ar/partners/prof-dr-ashraf-moharram | 1.93s | 2.39s | 291 KB |
| /ar/partners/shifa-…-al-shorouk | 1.15s | 1.44s | 350 KB |
| /ar/partners/global-medical-city | 1.66s | 2.22s | 431 KB |
| /en | 1.20s | 1.55s | 378 KB |
| **/ar/request-quotation** (static) | **0.43s** | 0.84s | 224 KB |

**65% of the Moharram page is RSC flight payload** — 169,060 bytes of it, to
deliver 3,976 characters of content. That figure is near-identical to the
169,285 bytes measured on `/en` after the `NextIntlClientProvider` fix, which
says it is a *fixed* per-page overhead, unrelated to the doctor.

The static page's 0.43s TTFB against 1.15–1.93s for the dynamic ones is the
honest measure of what the data fetching costs.

---

## 4. Country awareness — I was wrong, and the correction matters

I previously said production had no country-aware product behaviour beyond the
cookie-consent bit. **That was wrong.** Production has a real one:

- `src/Context/CountryContext.js` — a `CountryProvider` consumed by **14
  components** (home, top treatments, top providers, destinations slider, FAQ,
  the floating WhatsApp, the partner page).
- `RegionPicker` offers **every country in the world** as an origin, localized
  and sorted, with per-country currency persisted in an `mc_currency` cookie
  and a `router.refresh()` so server-rendered prices follow.
- A detection ladder: `?country=` → `localStorage` → cookie → **browser locale
  region** → timezone hint.

So the concept exists and is well built. The defect is *where it runs*:

**It is entirely client-side, and it never reads the IP signal the site already
receives.** `CountryProvider` is `'use client'` and starts at `useState('eg')`.
Cloudflare sends `cf-ipcountry` on every request — production already reads it,
but only in `src/proxy.js`, and only to derive the one consent bit.

Measured consequence, on the same URL at the same moment:

- the **server HTML** contains exactly one currency, `EGP`, and one `🇪🇬` flag;
  the string `GBP` appears **zero** times in it
- the **rendered DOM** in my browser showed `🇬🇧 GBP`

Which means:

1. **Googlebot only ever sees the Egyptian version.** All that country
   machinery is invisible to search — it can never earn a ranking.
2. **A non-Egyptian visitor is shown Egypt until hydration finishes**, then
   watches it change.
3. The better signal — the viewer's actual IP country — is already in the
   building, already trusted for a legal decision, and unused for the product.

Target's design resolves the country in middleware into `x-viewer-country`,
before render, and keeps it **additive**: the URL never changes, the set of
things on the page never changes, only annotation and ordering. That gets the
server-rendered answer production cannot get, without the cloaking risk that
substituting content by country would create.

---

## 5. `hreflang` — I called this a gap and it is not one

**I got this wrong, and the correction is worth more than the original claim.**

The HTML head genuinely carries no `hreflang` link elements — 0 on `/ar` and
`/en` provider pages, `/en`, `/en/treatments` and `/fr`. I stopped there and
reported nine locales with no alternates declared anywhere.

They are declared in the **sitemap**, which is a method Google supports equally:

| | |
|---|---|
| URL entries in the sitemap | 14,177 |
| entries carrying `xhtml:link` alternates | **14,177 (100%)** |
| total alternate declarations | 109,752 |

And they are correct where it counts. `/ar/partners/prof-dr-ashraf-moharram`
declares exactly `en`, `ar` and `x-default` — not all nine — because that
provider has only English and Arabic translations. Declaring a locale that
resolves to a `noindex` page would be worse than declaring nothing.

So the locale alternates are comprehensively and correctly implemented, and
target must **match** this rather than treat it as an opportunity. The lesson is
the one this project keeps relearning: a grep that finds nothing has found
nothing *in the place it looked*. Absence in the head was read as absence from
the site.

---

## 6. Two live defects found while doing this — both now fixed

**a. `/_next/image` returned 400 for all 28 `/images/*` assets. This one was
mine.** Yesterday's image-host commit narrowed `images.localPatterns` to
`/media/**`, on reasoning that belongs to `remotePatterns`: `localPatterns`
governs paths on our *own* origin, where there is no proxy to abuse. The
narrowing protected nothing and refused the logo in every header and footer,
the service cards, the badges and the map — **live for about 15 hours**.

Every gate stayed green, each for a good reason: the source files still serve
200, so a path check passes; the optimizer only fails at request time, so the
build compiles; and smoke asserts no route returns 5xx, while a broken `<img>`
sits inside a perfectly valid 200. It was found by counting `naturalWidth` in a
real browser.

**b. `deviceSizes` contained 3840, which delivers nothing and sometimes times
out.** Across all 2,051 images in the library: median width 697px, p90 1,536,
p95 1,955 — **only 1% exceed 3840**, so that candidate is an upscale for
essentially everything. Directus clamps to the source width anyway (a 3840
request returned byte-identical output to 2048 — 1,123,772 bytes both), so it
buys nothing when it succeeds. When it fails it fails badly: the homepage
doctor card, a 697×906 PNG, answers `Transformation timed out` after 9.3s at
3840 while 2048 serves in 1.3s. Since `next/image` puts the largest candidate in
the `src` fallback, that timeout is what any client without srcset support gets
— a broken image on the homepage, in both locales.

**The gate that would have caught both** is now in `scripts/smoke.mjs`: it
extracts every same-origin `<img src>` from five pages and fetches them,
retrying a 5xx once (upstream flakiness) but never a 400 (a pattern rule is a
decision, and it reproduces).

---

## What target should take, and what it should leave

**Take:** the editorial prose and its specificity; the derived FAQ; the price
honesty sentence; the sticky in-page nav; three always-reachable contact
affordances; the country *concept*; **the `h1` exactly as it is** — the entity's
name and nothing else; and the sitemap `hreflang`, which is complete and
correct.

**Leave:** the duplicated `h2`; headings used for form labels; the two heading
skips; the photo-first mobile hero; phone-number-first intake; 169 KB of flight
payload per page; and client-only country resolution.

---

## A note on this document's own reliability

Three claims in the first draft were wrong, and all three failed the same way —
**one instrument, unchecked against a second**:

| claim | what was wrong |
|---|---|
| "no `hreflang` anywhere" | grepped the HTML head; it is in the sitemap, on 100% of 14,177 URLs |
| "the `h1` carries four facts" | stripped tags to read text, absorbing sibling `<p>`s; the `h1` is just the name |
| "production has no country-awareness" | grepped product copy; `CountryContext` drives 14 components |

Each was corrected by measuring a second way. The pattern is worth naming
because it is the same one that has cost this project hours elsewhere: a read
that finds nothing has found nothing **in the place it looked**. Every number
in this document that has *not* been cross-checked by two instruments should be
treated as provisional.
