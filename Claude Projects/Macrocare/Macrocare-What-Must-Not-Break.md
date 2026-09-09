# What must not break

**2026-09-09.** Measured from Search Console and from production's own 2,412
enquiries — which carry `referrer`, `landing` and `source_url`, so the whole
funnel is observable end to end rather than inferred.

---

## The funnel, in three numbers

**1. 92% of enquiry traffic comes from Google.**

| referrer | enquiries |
|---|---|
| www.google.com | 362 |
| (direct) | 18 |
| www.bing.com | 7 |
| Google Android app | 5 |
| google.com.eg | 3 |
| facebook / instagram / msn | 5 combined |

Social is a rounding error. **Google is not a channel here, it is the channel.**
A ranking drop is a revenue drop the same week, with nothing to cushion it.

**2. They land DIRECTLY on a provider page — they do not browse in.**

| first landing page | enquiries |
|---|---|
| /ar/partners/shifa-specialized-hospital-al-shorouk | 29 |
| /ar/partners/prof-dr-ashraf-moharram | 26 |
| /ar/partners/global-medical-city | 16 |
| /ar/partners/mohamed-alaa-el-din-habib | 12 |
| /ar/partners/international-hospital-for-urology-and-nephrology-6-october | 11 |
| /ar/partners/sheikh-zayed-specialized-hospital | 11 |
| /en | 10 |
| /ar/partners/prof-dr-nabil-abdel-maksoud | 10 |
| /ar/partners/prof-dr-mostafa-wafik | 9 |

Nine of the top ten are `/ar/partners/<entity>`. The homepage appears once.

**3. They enquire from that same page.**

| page the enquiry was sent from | enquiries |
|---|---|
| /ar/partners/prof-dr-ashraf-moharram | 23 |
| /ar/partners/shifa-specialized-hospital-al-shorouk | 19 |
| /ar/partners/mohamed-alaa-el-din-habib | 16 |
| /ar/partners/global-medical-city | 16 |
| /ar/request-quotation | 13 |
| /ar/partners/sheikh-zayed-specialized-hospital | 13 |

`prof-dr-ashraf-moharram`: **26 landings, 23 enquiries.** Close to one in one.

### And Search Console shows the same people arriving

| query | clicks | the page it lands on |
|---|---|---|
| مستشفى شفا الشروق | 34 | shifa-specialized-hospital-al-shorouk |
| دكتور اشرف محرم | 23 | prof-dr-ashraf-moharram |
| مستشفى زايد التخصصى | 12 | sheikh-zayed-specialized-hospital |
| دكتور مصطفى وفيق كلى | 13 | prof-dr-mostafa-wafik |

Two independent systems, the same loop:

> **Arabic entity-name search on Google → lands on `/ar/partners/<slug>` →
> enquires from that page.**

---

## What follows, and it is not what a generic SEO checklist would say

**The `/ar/partners/<slug>` URLs are the entire asset.** Not the homepage, not
category pages, not the blog. A migration that keeps 14,177 URLs alive and moves
those fifty has destroyed the business while scoring 99.6% on a URL-parity test.

**Arabic is the money locale.** Every converting page above is `/ar/`. English
appears once, at `/en`. Any regression in Arabic rendering, RTL layout, or an
Arabic name is a direct revenue regression — and Arabic is exactly where
mangling has bitten this project before (the `u0645` incident, the stripped
escapes repaired today).

**Nobody browses.** They arrive on a provider page from a search and act there.
So that page must be complete alone: the name, the specialties, the location, an
image, and a way to enquire. Anything reached only by navigating from a hub is
reached by almost nobody.

**CTR is 0.8% at position 13.4** — 343,000 impressions producing 2,880 clicks.
Rank is not the binding constraint; the result's *appearance* is. That is what
the image-host fix and `max-image-preview` shipped today address, and it is worth
more here than another ranking point.

---

## What this changes about the cutover gate

`test/seo-signals.test.mjs` samples one URL per route shape. That is the right
shape for catching a broken renderer and the wrong shape for protecting this
business: it would pass while every provider page 404'd, as long as one did not.

The cutover gate must instead take **the specific URLs that earn**, from
production's own data:

1. every `/ar/partners/<slug>` that has produced an enquiry (the ~50 above and
   their tail), and
2. every URL with a Search Console click in the last 90 days,

then assert, for each, against target Macrocare:

- it resolves **200 at the same path**, or 301s to a page that does
- the Arabic name renders identically, byte for byte
- canonical, hreflang and `max-image-preview` are present
- an image resolves
- the enquiry affordance exists

Any single failure is a revenue regression, not a warning. A sampled gate cannot
see it, because the sample would have to include exactly the page that broke.

---

## The one number to watch after cutover

**2,880 clicks / 343,000 impressions over 90 days**, and **2,412 enquiries** in
the corpus. Not sitemap size, not indexed-page count, not average position.
Enquiries from `/ar/partners/` pages is the number that means the business is
working, and it is observable in `requests` on day one because production's own
attribution came across with them.
