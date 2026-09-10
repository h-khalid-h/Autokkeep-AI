# Collect, complete, transform — what the numbers say to do

**Measured 2026-09-10** against the Corebase corpus, mid-rebuild. Every figure
below is a query, not an estimate.

---

## The one number that decides the strategy

```
published providers = 413,060
  named             = 413,047   (100%)
  with any prose    =      92   (0.02%)
  with any image    =      92   (0.02%)
  with a country    =  71,413   (17.3%)
```

**Ninety-two.** Everything else — 412,968 pages — is a name and an address.

Production, for comparison, publishes 14,177 URLs, and the median page among its
ten highest-earning carries **5,216 characters** of specific editorial prose.

So the plan as it stands would publish **twenty-nine times production's URL
count, at roughly one four-hundredth of its content depth.** That is not a
bigger version of Macrocare; it is a different and worse thing wearing its name.

This matters against the standing requirement — *no drop in traffic while
improving it*. Mass thin content is not neutral. Google assesses quality at site
level, production's own sitemap already has an `isThinContent` filter that would
drop these, and the pages that earn today would be sharing a domain with four
hundred thousand that cannot.

**The optimal strategy is therefore not to collect more. It is to complete what
is published, and to publish far less.**

---

## COLLECT — the corpus is not the constraint

The instinct when coverage looks thin is to crawl more. The numbers refuse it.

**The two largest practitioner sources publish nothing at all:**

| source | records held | addresses | on PUBLISHED entities |
|---|---:|---:|---:|
| openstreetmap | 1,350,644 | 528,484 | **410,890** |
| bookimed | 85,824 | 69,115 | 2,061 |
| altibbi | 102,658 | 21,034 | **0** |
| vezeeta | ~136,373 nodes | 16,602 | **0** |
| macrocare.directus | — | 717 | 670 |

altibbi and vezeeta between them hold roughly a quarter of a million
practitioner records and contribute **zero** published entities. The outstanding
crawl backlog on those two — vezeeta 47,762, altibbi 64,975 — would add ~113,000
more rows that also publish nothing.

**The published estate is 99.5% OpenStreetMap.** Everything else is either draft
or a rounding error.

**Ten of twenty-two declared sources are deliberately not read**, each with a
recorded reason, and the reasons are sound: no structured data anywhere
(`yodawy`, `clinido`), 403 to a non-browser user agent (`mayoclinic`,
`yingchitech`), publishes only about itself (`healthskybio`, `businessfrance`,
`sgs`), or too small to matter (`my1health`: 519 URLs).

**The one genuinely binding absence is `google.places`** — billed per request,
and the only source that would supply exactly what the 412,968 thin providers
lack: photos, opening hours, ratings, and a phone number, for the OSM
facilities we already hold. That is a commercial decision, not a technical one,
and it should be taken deliberately rather than left as an unread row.

**Recommendation: pause breadth crawling.** It adds draft rows to a corpus that
already cannot publish what it has. Resume only for a source that completes
something already published.

---

## COMPLETE — where the value actually is, and none of it needs a new source

### 1. Country — and it needs no spatial join after all

**341,645 published addresses have no country.** I first proposed resolving them
by point-in-polygon against a boundary file. That was wrong, and finding out why
is the most useful thing in this document.

**OpenStreetMap was fetched PER COUNTRY.** There are 299 Overpass partitions,
each scoped to one country's boundary — IN 136,679 rows, RU 93,181, DE 91,890,
JP 75,130 — and `source_records.partition` carries that code on every row. A
feature's country is therefore a fact about how it was COLLECTED, not something
to infer from geometry.

The ingest was already reading it, as `osm_features.iso`. The address insert
simply took `addr:country` instead — a tag OSM mappers set on about 14% of
features — and ignored the column beside it. **One `COALESCE` closes the whole
gap**, taking country coverage from 17.3% to essentially complete, with no
boundary file, no PostGIS and no new dependency.

One wrinkle, worth knowing: **51 of the 299 partitions are US states**
(`US-AK` … `US-WY`), because the United States is too large for a single
Overpass query. Those are ISO 3166-2 subdivisions; the country is the part
before the hyphen, and writing `US-TX` into a column whose CHECK demands two
letters would abort the ingest.

**This is the third time on this corpus.** altibbi had the country in `region`,
vezeeta had it in a BreadcrumbList, OSM had it in the partition. The pattern is
not that country data is missing — it is that **the country keeps arriving
somewhere other than the column named country**, and the reflex to go and fetch
more has been wrong every time.

### 2. The Arabic specialty vocabulary — the money locale

The ingest reports **~28,000 practitioner-specialty labels it does not
understand**, and they are the commonest terms in the language that earns:

| label | count | |
|---|---:|---|
| طب عام | 5,586 | general medicine |
| الأنف والاذن والحنجرة | 4,524 | ENT |
| طب اسنان | 4,285 | dentistry |
| نسائية وتوليد | 2,556 | obstetrics & gynaecology |
| طب أطفال | 2,387 | paediatrics |
| الجلدية والتناسلية | 2,297 | dermatology |
| باطنية | 1,898 | internal medicine |
| القلب والاوعية الدموية | 1,386 | cardiology |
| جراحة عامة | 1,223 | general surgery |
| جراحة العظام والمفاصل | 993 | orthopaedics |

An alias table, exactly like `country_name_aliases`. Ten rows covers the top
28,000 occurrences. Every converting page on production is `/ar/`.

### 3. Prose and images — and the honest answer is that they cannot be completed

There is no source that will supply editorial prose for 400,000 OSM clinics.
Wikidata favours institutions notable enough to have an article; Google Places
supplies photos and hours but not prose. **This gap is not closable by
collection**, which is precisely why the answer is publication policy rather
than data acquisition.

---

## TRANSFORM — the pipeline, and the rule it is missing

The ingest is now **1.3–2.3× faster** on the statements that dominated it
(migrations 0192/0193 removed a per-row `to_jsonb(NEW)` from two triggers). The
residual cost is index maintenance on a 1.53 GB spine, which is inherent.

**The missing piece is not speed. It is `publish on evidence, not on
existence`** — the principle migration 0185 already applied to medication and
device, and never extended to providers.

A defensible bar for a provider page, in descending strength:

1. it carries prose or an image, **or**
2. it has a priced offering, **or**
3. it is the subject of a real enquiry or search click, **or**
4. it has at least a phone number and a resolved country

Everything below the bar stays `draft`: **retained, queryable, and available to
aggregation pages — but not its own URL.** Nothing is discarded. Corebase keeps
it; the channel does not publish it.

### What this does NOT mean

It does not mean losing the coverage. **A page listing forty pharmacies in Nasr
City is valuable even when each pharmacy has only a name — the LIST is the
content.** Forty individual pages each containing one name are not.

So the thin estate becomes what it is actually good for: the substance of
place × speciality aggregation pages, and the rows behind a search. That is a
better use of 400,000 facilities than 400,000 soft 404s.

---

## The order of work

| # | action | measured basis | needs |
|---|---|---|---|
| 1 | Publish on evidence for providers | 412,968 of 413,060 are name-only | one migration + a rebuild rule |
| 2 | Country from the OSM partition | 341,645 published; the code was already loaded | **one COALESCE, done** |
| 3 | Arabic specialty aliases | ~28,000 labels, the money locale | one alias table |
| 4 | Decide on `google.places` | the only source that fills the real gap | a budget decision |
| 5 | Resume breadth crawling | — | **only after 1**, or it adds drafts |

Steps 1–3 need no new source, no API key and no crawling. They are the whole of
the near-term value.

---

## What I got wrong on the way here, since it shaped the earlier advice

I spent significant effort recovering country data for **altibbi** and
**vezeeta** — correcting a real error, since "Gulf coverage is a sourcing gap"
was false and altibbi holds 13,515 Saudi practitioner addresses. That correction
stands.

**But both sources publish zero entities, so that recovery changes nothing a
visitor sees today.** It makes the data correct for when they publish, which is
worth having and is not the same as an improvement. The number that governs the
feature is OpenStreetMap's, and I had given the alias tables the larger share of
the emphasis while the 341,645-row spatial join sat deferred.
