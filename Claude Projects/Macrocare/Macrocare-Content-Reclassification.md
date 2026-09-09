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

## What is not decided here

- Whether `property` (6 items) belongs in the advisory surface rather than the
  patient catalogue. It is mis-modelled either way; that is separate work.
- `emergency` (5) stays app-only. Publishing "Heart Attack" as a browsable
  catalogue entry is worse than not publishing it, and the mobile app hardcodes
  that category's UUID.
- Which of the two duplicate URLs is stronger. That needs Search Console data,
  which is a measurement nobody has taken yet.
