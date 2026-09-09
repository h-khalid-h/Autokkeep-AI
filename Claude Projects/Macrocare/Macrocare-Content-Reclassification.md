# Reclassifying what production had nowhere to put

**2026-09-09.** Production has no Medications or Devices surface, so things that
are drugs and devices were filed as blog posts and catalogue items instead.
Target Macrocare has the kinds. This is the assessment of what moves where, and
the one rule that must not be broken while moving it.

---

## THE RULE: a URL that ranks is an asset, and reclassifying moves URLs

**macro.care is the #1 organic result for `كيترودا`** — measured 2026-09-09,
above altibbi, above Vezeeta, above Al-Nahdi, and above **Keytruda.com, the
manufacturer's own site**. It holds that position at:

```
https://macro.care/ar/blog/keytruda
```

A blog post. About a drug.

Reclassifying it to a medication moves it to `/ar/medications/keytruda`, and a
URL that changes without a redirect starts again from nothing. Google passes
ranking through a **301**, not through a new page with the same words on it.

So the rule for every item below:

> **No reclassification ships without a 301 from the old URL to the new one.**
> Both locales. Verified with `curl -I`, because a redirect that returns 200 or
> 302 is not the one that passes ranking.

The alternative — keep the old URL and mount the new kind at the old prefix — is
worse: it re-creates exactly the "nowhere else to put it" problem this work
exists to end.

**Do not create the new URL before the redirect exists.** `unstable_cache`
stores a not-found for the whole revalidate window, so requesting a URL before
its row exists pins a 404 on it that only a deploy clears.

---

## What is actually there

### Blog posts — 242 total

| classification | count | what it is |
|---|---|---|
| **medication** | **38** | branded drugs with their INN in the title |
| **procedure** | 6 | surgeries and interventions |
| genuine article | 198 | real editorial — leave as blog |

The 38 are unambiguous: `Keytruda (Pembrolizumab)`, `Ozempic (Semaglutide)`,
`Humira (Adalimumab)`, `Sovaldi (Sofosbuvir)`, `Tagrisso (Osimertinib)`,
`Zytiga (Abiraterone)` and 32 more — brand, international nonproprietary name,
strength in mg. These are drug monographs, not articles.

The 6 procedures include `gastric-sleeve-surgery`, `microwave-ablation` and
`pancreaticoduodenectomy-whipple-procedure` — treatments filed as blog because
they arrived after the catalogue was set.

### Catalogue — 273 items

| kind | count | today |
|---|---|---|
| treatment | 199 | published, routed |
| diagnostic | 31 | published, routed |
| **medication** | **10** | not routed — no surface |
| service | 9 | published, routed |
| **device** | **6** | not routed — no surface |
| property | 6 | mis-modelled: advisory assets in a patient catalogue |
| app_service | 5 | not routed |
| emergency | 5 | app-only |
| subscription | 1 | not routed |
| meta | 1 | not routed |

**So medications exist in two places at once**: 38 as blog posts and 10 as
catalogue items. Any migration has to reconcile them or it will publish the same
drug twice.

---

## Three faults to fix while moving, not after

**1. Two drugs have two URLs each — they compete with each other.**

```
/blog/inlyta                and  /blog/inlyta-kidney-cancer
/blog/ibrance-palbociclib   and  /blog/ibrance-palbociclib-125-mg-targeted-therapy-for-breast-cancer-ibrance-palbociclib
```

One drug, two pages, splitting their own signal. Pick the stronger URL, 301 the
weaker one into it, merge any content the weaker one has that the stronger lacks.
Which is stronger is a measurement (Search Console impressions), not a guess.

**2. 26 slugs repeat the brand inside themselves.**

```
kisqali-200-mg-breast-cancer-treatment-kisqali-ribociclib
xalkori-crizotinib-250-mg-targeted-therapy-for-lung-cancer-xalkori-crizotinib
```

A generated-slug bug: brand and INN appended twice. It is ugly in a result and
dilutes the slug's keyword signal. **Fix on the move, never before** — renaming
a slug in place is a second URL change and a second redirect for no gain.

**3. The titles carry the same duplication.**

> `Brukinsa (Zanubrutinib) 80 mg – Targeted Therapy for Blood Cancers  Brukinsa (Zanubrutinib)…`

The brand+INN is repeated inside the title. Google truncates around 60
characters, so the visible part is spent saying the same thing twice.

---

## The compliance question, stated plainly

There is a standing decision in CLAUDE.md, taken 2026-08-27:

> **Medicines/devices: NO web publication, NO commerce.** Stays so until a named
> compliance owner signs off.

Corebase reflects it: `medication` and `device` are both `is_public = false`
today, so target Macrocare currently **withholds** them.

The instruction to publish them in target Macrocare reverses that decision. That
is the owner's call to make and it is a reasonable one — the pages already rank,
already reach patients, and are already public as blog posts, so withholding
them in the new platform would *lose* reach that exists today rather than
prevent exposure that does not.

But it should be a decision, not a side effect. Two things follow from it:

- **These are prescription-only medicines** — Keytruda, Humira, Opdivo,
  Tecentriq are hospital-administered oncology and biologic products. A page
  about them is medical information, not a product listing. No price, no cart,
  no "order" affordance — the existing pages are informational and must stay so.
- **`partners_catalog` is publicly readable via the API**, so a price row on a
  regulated kind publishes even with no route. That trap is already documented
  and still applies.

Flipping `is_public` on those two kinds is one migration. It is deliberately not
included here, because it should carry the owner's explicit sign-off in its own
commit message rather than arrive inside a reclassification.

---

## Order of work

1. **Redirect map first.** Old URL → new URL for all 44 moving items, both
   locales, before anything moves.
2. **Reconcile the duplicates** — the 10 catalogue medications against the 38
   blog medications. Same drug in both places gets one home.
3. **Transform in the ingest**, deriving the medication/device kind from the
   source rather than hand-sorting: the INN-in-title pattern is what identified
   these and it is reproducible.
4. **Flip `is_public`** on medication and device — separately, with sign-off.
5. **Verify the redirects serve 301**, then request the new URLs. Not before.
6. **Re-check the ranking** on `كيترودا` after Google recrawls. It will dip
   during the transition; a 301 recovers it, a missing one does not.

---

## Measured in Search Console, 2026-09-09 — the numbers this must protect

**Site-wide, last 90 days:** 2,880 clicks · 343,000 impressions · CTR 0.8% ·
average position 13.4.

**And the top queries change what "protect the ranking" means:**

| query | clicks | impressions |
|---|---|---|
| مستشفى شفا الشروق | 34 | 1,422 |
| دكتور اشرف محرم | 23 | 151 |
| مستشفى السعودي الالماني | 19 | 4,449 |
| مستشفى السلام الدولى | 16 | 3,736 |
| دكتور نبيل عبد المقصود | 16 | 91 |
| مستشفى الكاتب | 14 | 1,021 |
| macrocare | 13 | 88 |

Nine of the top ten are **an Arabic hospital or doctor NAME**. This site's
traffic is not "best cardiologist in Cairo" — it is people looking up a specific
entity they already have in mind.

That is the single most important fact for the migration, and it points
somewhere different from where a generic SEO checklist would:

- **The entity pages ARE the asset.** Provider and doctor pages, their Arabic
  names, and their slugs. Anything that moves one of those URLs, or degrades an
  Arabic name, costs traffic immediately.
- **CTR is 0.8% at position 13.4** — the site is *seen* 343,000 times and
  clicked 2,880. Rank is not the constraint; the result's appearance is. That is
  exactly what today's image fix and `max-image-preview` address, and why the
  thumbnail work matters more here than another ranking point would.
- **Target Macrocare inherits this only if entity URLs survive byte-for-byte**,
  or carry a 301. The kernel keeps production's own uuids and slugs, which is
  what makes that possible — but it has to be verified per URL, not assumed.

### The duplicate drug pages, settled with data

**Inlyta** — combined 2 clicks, 262 impressions, position 8.5:

| URL | clicks | impressions |
|---|---|---|
| /ar/blog/**inlyta** | **2** | 98 |
| /ar/blog/inlyta-kidney-cancer | 0 | 107 |
| /en/blog/inlyta-kidney-cancer | 0 | 47 |
| /en/blog/inlyta | 0 | 5 |

**Ibrance** — combined 11 clicks, 2,170 impressions, position 11.1:

| URL | clicks | impressions |
|---|---|---|
| /ar/blog/**ibrance-palbociclib** | **8** | 1,086 |
| /en/blog/**ibrance-palbociclib** | **2** | 443 |
| /en/blog/ibrance-palbociclib-125-mg-…-ibrance-palbociclib | 1 | 482 |
| /ru/…-125-mg-… | 0 | 73 |

**Decision: the SHORT slug wins both, and the evidence is clicks, not
impressions.** Ibrance is unambiguous — 10 clicks against 1, on 2.75× the
impressions. Inlyta is the more interesting case: the long slug earns MORE
impressions (154 vs 108) and **zero clicks**. Google shows it and people do not
choose it. Impressions without clicks is not a stronger page; it is a page
competing with its own better twin and losing.

So: keep `inlyta` and `ibrance-palbociclib`, 301 the long variants into them,
and merge across before deleting anything.

**A side finding I got WRONG, corrected here rather than deleted.** I read the
`/fr/`, `/it/`, `/ru/` and `/tr/` impressions (73 on the Russian Ibrance page
alone) as an indexing leak and wrote that those locales should be noindexed.
Then I fetched them:

```
/ru/blog/ibrance-…   robots=noindex, follow   canonical -> /en/blog/ibrance-…
/fr/blog/inlyta      robots=noindex, follow   canonical -> /en/blog/inlyta
/it/blog/inlyta      robots=noindex, follow   canonical -> /en/blog/inlyta
/tr/blog/ibrance-…   robots=noindex, follow   canonical -> /en/blog/ibrance-…
```

Production already does exactly the right thing. The impressions are residual —
Google still surfaces a page for a while after being told to drop it, and
`noindex, follow` is the instruction, not an immediate deletion. **Nothing to
fix, and target must not "improve" this by changing it.**

The lesson is the one this file already turns on: Search Console reports what
Google DID, and the page reports what the site SAYS. Reading a traffic number
without fetching the page invents a bug.

## What is not decided here

- Whether `property` (6 items) belongs in the advisory surface rather than the
  patient catalogue. It is mis-modelled either way; that is separate work.
- `emergency` (5) stays app-only. Publishing "Heart Attack" as a browsable
  catalogue entry is worse than not publishing it, and the mobile app hardcodes
  that category's UUID.
- Which of the two duplicate URLs is stronger. That needs Search Console data,
  which is a measurement nobody has taken yet.
