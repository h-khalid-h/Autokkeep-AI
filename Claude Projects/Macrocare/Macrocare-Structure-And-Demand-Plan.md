# Macrocare — structural fixes and demand expansion

My analysis of the two proposals, checked against what Macrocare actually is.
Where I disagree with them I say so and why.

## The measurements everything below rests on

Taken from Directus and production, not assumed:

| | count |
|---|---|
| catalog items | **168** (published) |
| categories | 23 |
| `categories_kinds` (M2M) | 34 |
| `catalog_kinds` | 7 |
| specialties | 55 |
| partners | 297 rows / **295** top-level |
| partner × specialty pairs | ~2,639 |
| governorates (destinations) | 53 |
| `partners_catalog` (priced offerings) | **1,739** |
| blogs | 241 |
| sitemap URLs | ~9,917 |

Two of these change the argument, so they come first.

---

## Correction 1 — the URL case is built on a premise that isn't true here

The proposal argues: categories overlap, an overlapping parent can't yield a
unique canonical path, therefore `/treatments/{specialty}/…` forces a
single-parent lie.

**In Macrocare, `catalog.category` is a single UUID.** I checked a live row:

```json
{"slug":"orthodontics-braces","kind":"treatment","category":"cef1a3d6-…"}
```

The M2M that exists is `categories_kinds` (34 rows) — *categories to kinds*, not
*items to categories*. Every catalog item has exactly one category. So the
current path is unique today, and "many:1 collapse" isn't a migration case that
exists in this data.

That doesn't make the URL fine. It makes the *reasons* different, and weaker:

1. **`/diseases/` is factually wrong.** `/en/treatments/advanced-diagnostics/diseases/colonoscopy`
   — a colonoscopy is a procedure. This is the real defect, and it gets worse the
   moment real conditions exist, because then the word means two things.
2. **The path is coupled to a taxonomy that will change.** Categories are an
   editorial device. Renaming or re-parenting one currently breaks every URL
   beneath it. That's a latent cost, not a present bug.

So: flatten, but for reason (1) primarily. And the honest expectation is a
*modest* SEO gain plus a real correctness gain — not the large win the
overlapping-parents framing implies.

## Correction 2 — don't rename `/treatments/` to `/procedures/`

The proposal's vocabulary is model-driven. Macrocare's should be patient-driven.

"Treatment" is what patients search, what the nav says, what the catalog kind is
called (`kind: "treatment"`), and what nine locales of UI copy already say.
`/procedures/` buys nothing in search and costs a vocabulary migration across
every locale plus the app and Healsy, which share this backend.

**Target shape:**

```
/treatments/{slug}                     ← flattened, canonical
/conditions/{slug}                     ← new
/specialties/{slug}                    ← hub (exists)
/partners/{slug}                       ← exists
/destinations/{city}/{treatment}       ← exists, transactional
/treatments/category/{slug}            ← category becomes a hub, not a path parent
```

I agree with the proposal on the important half: **the category stops owning the
URL and becomes a filter and a hub page.** That is what an editorial grouping is
for.

## Correction 3 — the counts fix needed one part, not three (done today)

The proposal gives three parts: one source, one epoch, one definition. Only the
third was the actual problem, and it is now fixed (`3b4e9aa`).

Measured before:

| surface | number | actually counts |
|---|---|---|
| `/en/specialties` | 2,639 "verified provider listings" | partner × specialty pairs |
| `/en` | 250+ "Verified providers" | banded floor of published partners |
| `/en/partners` | 295 partners | partners with `parent=null` |
| Directus | 297 | all partner rows |
| `llms.txt` | "54 specialties" | **hardcoded; Directus has 55** |

Only `llms.txt` was wrong. The rest were all correct and meant different things —
a partner practises ~9 specialties, so the junction sum is ~9× the entity count.
The failure was one word, "provider", denoting an entity in one place and a
junction row in another.

`src/utils/networkMetrics.js` now names each metric with its definition. The
specialties headline reads *"55 medical specialties covered by 295 verified
providers"* — 295 matching the directory exactly. `llms.txt` lost its hardcoded
count rather than gaining a dynamic one: it is a static template, so any number
in it is guaranteed to drift, and a wrong count on the surface AI crawlers read
is worse than none.

**The epoch machinery is not needed.** ISR skew is real but bounded by the
revalidate window, and once definitions agree the numbers differ by hours of
partner additions — not by 9×. Revisit if a live counter ever goes on the page.

---

## Correction 4 — the assertion log is the right idea at the wrong time

Both documents assume an entity/assertion architecture: append-only log,
provenance, trust lattice, lenses, ⊥, epochs, datalog-derived indexability.

That machinery solves **multi-source contradiction at scale**. Macrocare has 297
curated partners entered by staff, and one backend. There is no contradiction
problem yet. Building it now would mean:

- implementing a bitemporal log inside Directus, which is built for direct CRUD —
  losing the admin UI that is the reason to use Directus at all;
- making three clients (website, Macrocare App, Healsy) query resolved views
  instead of collections;
- adding an operational surface to a team with **no staging environment**, where
  this session found a name regex rejecting `O'Brien` and four queries missing
  their `,en-US` fallback.

**Build the log when contradiction actually exists** — when the partner portal
lets partners assert about themselves, or when JCI/ISO/EDA registry sync starts
disagreeing with staff entry. That is the trigger. Not before.

What survives from the proposal, and should be adopted now:

- **The regime table is good thinking.** Module boundaries really are data-regime
  boundaries, and the write/history/deletion/PHI columns are the right axes.
- **"Content describes, never establishes."** A blog post must not create an
  accreditation badge. Enforceable by convention and review, today, for free.
- **"Orders → Partners as score, never as membership."** Ranking trust by
  outcomes from orders routed by trust is a feedback cycle. Worth writing down
  before someone builds it.
- **The snapshot rule** — below, and it is the most valuable idea in either
  document.

---

## The one backend change worth making immediately: freeze the quote

> **An order snapshots the offering. It never references it.**

A coordinator quotes $4,000. A price assertion later resolves that offering to
$4,500. If the quote holds a live reference, the number silently changes and the
patient is right to be angry — after they have booked travel.

In medical tourism the quote precedes travel by weeks and the disputed figure is
four or five digits. This is a live business risk with 1,739 priced offerings
already in the system, and it costs a few columns:

```
quotation_line / order_line
  offering_id        -- provenance pointer, NOT a price source
  quoted_price       -- frozen at quote time
  quoted_currency
  quoted_basis
  fx_rate
  quoted_at
```

No epoch table needed; `quoted_at` plus Directus revisions on `partners_catalog`
reconstructs what the catalog said. Do this before the partner portal ships,
because that is when prices start changing without a coordinator watching.

---

## The actual opportunity: conditions, and what they unlock

This is where I agree with the proposal most strongly, and it has little to do
with URLs.

**The site asks a question its catalog cannot answer.** The homepage intake is
*"Hi, Tell us your medical complaint"* — free text. A patient types "breast
cancer" or "knee pain". The catalog holds "modified radical mastectomy" and
"total knee replacement". Nothing bridges them.

Two Directus collections close it:

```
conditions                 slug, translations, review fields, status
condition_catalog          condition → catalog item, relation, line
                           relation ∈ treats | diagnoses | screens | prevents | palliates
```

`relation` is the part that matters and the part a naive "belongs to" would lose:
a coronary angiogram **diagnoses** coronary artery disease; a TAVI **treats**
aortic stenosis; a statin **prevents**. Collapsing those is exactly how a
diagnostic test ends up filed under `/diseases/`.

What it unlocks, in order of value:

1. **Intake routing.** complaint → condition → treatments → offerings → partners
   with the right capability, filtered to the patient's country. This is the
   product payoff and it is worth more than the SEO.
2. **The larger keyword space.** "breast cancer treatment cost" against
   "modified radical mastectomy price" — roughly an order of magnitude more
   volume, and earlier in the funnel, which is where a considered purchase
   starts.
3. **Internal linking.** Conditions become hubs. Today the blog is an island;
   conditions give 241 posts something topical to link into.

### Conditions are YMYL — gate them, don't dump them

Thin auto-generated disease content does not rank and can drag the domain. The
requirement is a named author with credentials, a review date, and review
currency. That is three fields and a filter, not a datalog program:

```
reviewed_by     → clinician (name + credential, rendered as MedicalWebPage.reviewedBy)
reviewed_at     → date       (rendered as lastReviewed)
review_expires  → date       (18 months is the usual bar)
```

**Sitemap includes a condition only when it has a current review and at least
three linked treatments.** Unreviewed conditions stay live for direct traffic and
out of the sitemap. Ship in waves.

**Arabic is where the yield is.** Competition for `علاج سرطان الثدي في مصر` is a
fraction of the English equivalent, and Macrocare already has real Arabic
content and an Arabic-first audience. Start the condition wave in Arabic, not
English.

### Do not build `/destinations/{city}/conditions/{disease}`

53 cities × N conditions is a doorway pattern for the one page type that gains
nothing from localisation. Treatment pages are transactional and
geography-sensitive; condition pages are informational and global. Keep the
cross-link, skip the cross-product.

---

## Demand expansion: the intent surface, wide

The brief asks for any-intent coverage that converts to leads. Here is the full
intent map for medical tourism against what Macrocare covers today.

| intent | example query | covered | verdict |
|---|---|---|---|
| **Condition** | "breast cancer treatment cost" | ✗ | **build** — largest gap |
| **Cost** | "how much is IVF in Egypt" | partial | **build** — 1,739 real prices, underexposed |
| **Comparison** | "Turkey vs Egypt hair transplant" | ✗ | **build**, data-gated |
| Procedure | "rhinoplasty Istanbul" | ✓ | fine |
| Provider | "Memorial Ataşehir reviews" | ✓ | fine |
| **Recovery / aftercare** | "recovery time after LASIK" | partial | **cheap AEO win**, no new URLs |
| **Language / access** | "English-speaking doctor in Cairo" | ✗ | cheap *if* partners carry a language field |
| Logistics / visa | "medical visa for Egypt" | blog only | blog cluster, low priority |
| Insurance | "does insurance cover treatment abroad" | ✗ | blog cluster |
| Symptom | "knee pain climbing stairs" | ✗ | **defer** — YMYL risk, low commercial intent |

### The three worth building, and why they are not doorway pages

**1. Conditions** — net-new inventory, gated on clinical review. Covered above.

**2. Cost pages, global not per-city.** "X cost" is enormous volume. Macrocare
has 1,739 real offerings, so a page can state a genuine range from genuine data —
that is the opposite of thin. One page per treatment, showing the real min–max
across the network with the count of contributing providers, plus
`AggregateOffer`. The defensibility is the data: a competitor can write the
words, they cannot produce the range.

**3. Comparison, strictly data-gated.** `{treatment} in {A} vs {B}` — generated
**only** where both cities have real priced offerings for that treatment. That
gate is what separates this from a doorway farm: with 1,739 offerings across 53
governorates the eligible set is a few hundred pages, not 53². Comparison tables
are also the format AI assistants extract most readily.

### The AEO layer, which is nearly free

Macrocare already ships `llms.txt`, `AISummary` and FAQ schema. What is missing
is cheap and compounding:

- **A direct-answer opening sentence** on every cost and treatment page — "A hair
  transplant in Istanbul costs $1,800–$3,500 across 7 verified providers." AI
  answers lift sentences; give them one worth lifting.
- **Extractable tables** on comparison and cost pages.
- **`MedicalWebPage` + `reviewedBy` + `lastReviewed`** on conditions — the same
  three fields that gate the sitemap, rendered.
- **Real ranges in `AggregateOffer`**, sourced from `partners_catalog`.

The AI-crawler block being lifted is what makes all of this pay; before that it
was inventory nobody could read.

---

## Redirects: as data, but not as a table

Agree with the principle, disagree with the machinery. A Postgres `redirect`
table with a recursive CTE is more than Macrocare needs; a generated JSON map
consumed by middleware is enough, and testable in CI.

The two rules the proposal gets right and that I would enforce in a **build-time
check, not at serve time**:

- **Never chain.** A→B then B→C must resolve A→C.
- **Never cycle.** I hit this today: `Aseer → aseer` shipped as a Next redirect,
  and **Next matches redirect sources case-insensitively**, so the rule matched
  its own target and `/destinations/aseer` entered a 50-hop loop on production. A
  case-only rename cannot be a redirect at all — normalise at the consumer.

And the pre-cutover step that matters most: **emit the map, diff it against a
full crawl of the live site, and treat every live URL absent from
`redirect ∪ new_routes` as a page you are about to drop silently.** Orphans get
410, never a soft redirect to the homepage.

---

## Order of work

1. **Counts** — done (`3b4e9aa`).
2. **Conditions model + Arabic-first wave.** No URL change. Highest value, lowest
   risk, and it is the piece the intake needs.
3. **Cost pages** from existing offering data. No new model.
4. **URL flatten + redirect map**, done once, with conditions already live so
   routing is only touched once.
5. **Comparison pages**, data-gated, after cost pages prove the format.
6. **Quote snapshot** — backend, independent of all the above, before the partner
   portal.

Rankings dip for two to six weeks after a restructure of step 4. Conditions and
cost pages are net-new inventory rather than a replacement, so steps 2–3 should
be live and indexed *before* step 4 moves anything.

## What I would not do

- Build the assertion log, trust lattice or datalog gates until a partner portal
  or registry sync creates real contradiction.
- Rename `/treatments/` to `/procedures/`.
- Add the epoch/metric-invalidation system now that definitions agree.
- Build `/destinations/{city}/conditions/{disease}`.
- Generate symptom pages.
