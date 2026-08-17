# Macrocare — Price Review (generated 2026-08-16)

## The contract

`partners_catalog.price` is **US dollars**. Every consumer treats it that way:
`topTreatments.js` and `entityTreatments.js` both call `usdToBase(price)`, and the
`AggregateOffer` structured data publishes `priceCurrency: "USD"`. The site converts to the
visitor's currency itself. An EGP figure typed into this field is published at roughly **50x**
the real price. The `currency` column now defaults to USD and says this at the point of entry.

Priced offerings: **1,965** · min $25 · median $7,000 · max $150,000

## Rows worth a human check

These are priced above $20,000 on an item that is normally an outpatient consultation, scan,
test or minor aesthetic procedure — the shape of an EGP amount entered without conversion.
They are NOT auto-corrected: only the person who entered them knows whether the figure is a
package price, a typo, or the wrong currency.

| Price (published as USD) | Item | Provider | Live to visitors? |
|---|---|---|---|
| $150,000 | `non-surgical-skin-tightening` | Memorial Bahçelievler Hospital - Istanbul | **YES — partner is published** |
| $100,000 | `consultation` | Prof. Dr. Mohamed Al-Sofy | No — partner is draft |

Only the first is visible today. $150,000 for a non-surgical skin tightening is the single most
implausible price on the site; it also sets the ceiling of that treatment's price range in the
`AggregateOffer` structured data, so search engines are being told it too.

## The low end, checked too

Nothing is implausibly CHEAP in public. The only major procedure under $300 is a $60 gallbladder
removal belonging to a partner literally named "new test" — and that partner is **draft**, so the
published-partner row filter keeps it off the site entirely. Two items show a price spread of
100x or more across their providers (`consultation` $25–$100,000, `gallbladder-removal-surgery`
$60–$9,000); in both cases the extreme end is one of the rows above, not a systemic problem.

## RESOLVED 2026-08-17 — care-hub home nursing

The owner confirmed the $20,000 was **20,000 EGP**. Corrected to **$400 USD** at the platform's
own anchored rate (1 USD = 50 EGP, `FX_AS_OF 2026-07-20`), with the provenance written onto the
row (`attributes.price_corrected`, `was`, `rate`, `confirmed_by`) so the change is auditable.

That confirmation is worth more than the single row: it proves operators **do** type local
amounts into a USD field. The field now defaults to USD and warns about exactly this at the point
of entry, which stops the next one.

## Re-audit under that finding — the high end is mostly SOUND

Reading every price above $50,000 as "what if this were EGP":

| price | as USD | if EGP | verdict |
|---|---|---|---|
| coronary artery bypass ×13 hospitals | $50–60k | $1,000–1,200 | **USD is right** — $1,200 for open-heart surgery is impossible |
| bone marrow transplant | $90k | $1,800 | **USD is right** |
| kidney transplant | $90k | $1,800 | **USD is right** |
| lung lobectomy | $70k | $1,400 | **USD is right** |
| colon cancer surgery | $90k | $1,800 | **USD is right** |
| **non-surgical skin tightening** | **$150k** | $3,000 | **NOT USD** — see below |

**That conclusion was too generous, and the test behind it was the wrong test.** Corrected
2026-08-17 — see "The CABG block" below. Asking "is this figure plausible as EGP?" only
catches a currency mix-up. It cannot catch a figure that is in the right currency and still
several times the market, which is what the bypass rows are.

## RESOLVED 2026-08-17 — the $150,000 skin tightening

The owner confirmed **150,000 EGP**. Row 1425 (`non-surgical-skin-tightening` at Memorial
Bahçelievler, Istanbul) corrected to **$3,000 USD** at the anchored rate (1 USD = 50 EGP,
`FX_AS_OF 2026-07-20`), with provenance on the row (`attributes.price_corrected`, `was`,
`rate`, `confirmed_by`).

Verified live in both locales: the page shows `$3,000` and the `AggregateOffer` now reads
`lowPrice: 3000, highPrice: 15000` — the $150,000 ceiling is gone from the structured data
search engines read.

That is the **second** confirmed case of a local amount typed into a USD field (after
care-hub's 20,000 EGP). Two out of two of the site's most implausible prices were the same
mistake, which is why the field now defaults to USD and warns at the point of entry.

## New since the home-delivery pages shipped

`care-hub`'s home-nursing row became reachable at `/en/at-home/cairo/home-nursing` when the
delivery-mode pages shipped. It was the EGP entry described above and is now **$400**.

The city hub deliberately did **not** headline that figure: a hub now shows a "starting from"
price only when at least three of its offerings are priced, because one price is an anecdote
rather than a range. Once more home offerings carry real prices, the hub starts showing a range
on its own.

## How to fix one

Directus → Partners Catalog → open the row → correct **Price** to the USD amount (and leave
Currency = USD). The treatment page, the destination page and the schema all update within
the hour.

## Note on a correction made today

Earlier in this session all priced rows were stamped `currency = EGP`, reasoning from
`BASE_CURRENCY = 'EGP'` in the country config. That was wrong: BASE_CURRENCY is the *display*
base the site converts INTO, not the currency prices are stored in. All 2,100 rows have been
corrected to USD and the field default and note now state the real contract.

---

## The CABG block — needs your decision (found 2026-08-17)

A full sweep of every `partners_catalog` row at or above $50,000 found that the coronary
artery bypass rows are not thirteen independent pricing decisions. They are one repeated
figure — **$50,000 or $60,000, flat, across ~15 partners in four countries** — which is the
signature of a bulk import, not of quoted prices.

The currency is not the problem here. The magnitude is.

**The clearest evidence is on the page itself.** `/en/destinations/cairo/coronary-artery-bypass-surgery`
renders provider cards reading *"Starting from $40,000"* and *"$50,000"* — directly above its
own FAQ answer stating that bypass surgery in Egypt costs **$5,000–$8,000**. A prospect
comparing prices sees the contradiction in a single screen, on the page whose entire job is
to win that lead.

| rows | figure | partners | live? |
|---|---|---|---|
| 393, 312, 955 | $50,000 | Cleopatra Cairo, Elite, Dar Al Fouad 6th October | **yes** — visible cards + JSON-LD `highPrice` |
| 231, 243, 261 | $50,000 | 3 × Andalusia (Alexandria/Maadi/Shalalat) | no — partner rows are draft, but the OFFER rows are published, so publishing the partner surfaces them instantly |
| 597, 783, 809, 834, 858 | $60,000 | 5 × Medicana (Istanbul, Izmir, Bursa, Konya, Sivas) | **yes** — JSON-LD `highPrice` |
| 438, 465, 491, 516, 542, 887 | $60,000 | 6 × Saudi German (Riyadh, Madinah, Hail, Aseer, Jeddah, Dubai) | **yes** — JSON-LD `highPrice` |

On `/en/treatments/advanced-surgery/diseases/coronary-artery-bypass-surgery` these set
`highPrice: 60000` against `lowPrice: 5000` across 25 offers — a 12× spread for one operation.

### Three more rows where one offer sets an implausible ceiling

| row | price | procedure / partner | page effect |
|---|---|---|---|
| 1808 | $90,000 | kidney transplant, dr-sherine-omar | `highPrice` 90,000 vs `lowPrice` 7,000 — **12.9×** the cheapest offer for the same procedure |
| 1219 | $70,000 | lung lobectomy, Memorial Şişli Istanbul | `highPrice` 70,000 vs `lowPrice` 3,000 — **23.3×** |
| 1800 | $90,000 | colon cancer surgery, Prof. Dr. Norbert Runkel | `highPrice` 90,000 vs `lowPrice` 6,000 — 15× (a German surgeon, so the least implausible) |

### One row that is contained only by a draft flag

Row **1657**: `$100,000` for a **consultation** (partner `prof-dr-mohamed-al-sofy`). Absurd
under any currency reading. Not reachable today only because the partner is draft — the offer
row itself is published.

### What I need from you

I will not change prices on inference; the $20,000 was corrected only because you confirmed
the intent. For the CABG block, the realistic options are:

1. **Divide by 10** — if the import multiplied, $5,000/$6,000 lands exactly on the range the
   site's own FAQ quotes for Egypt.
2. **Re-enter per partner** — if these were meant as genuine "up to" ceilings, they need real
   per-hospital figures, because a flat $60,000 across five Medicana cities cannot be right.
3. **Unpublish the offer rows** until real prices exist — the safest option, since the
   AggregateOffer schema publishes these to Google as facts about named hospitals.

Whichever you choose, I will apply it with provenance on each row (as on care-hub), verify
the rendered price and the JSON-LD in en and ar, and confirm the FAQ no longer contradicts
the cards on the same page.

---

## DECIDED AND ACTED 2026-08-18 — 34 prices withdrawn, none invented

The owner delegated the decision ("you decide, lead, i trust you decide on my behalf").
I did **not** invent any price: publishing a figure a provider never agreed to could mean
quoting a patient a price the hospital will not honour. I withdrew prices instead — a
missing price is honest, a wrong one is not, and the page falls back to "request a free
quotation", which is what the FAQ already tells visitors to do.

**Every original value is recorded** in `price_rollback.json`, committed beside this file
(99 rows: id, price, item, partner — 34 from the first pass, 63 consultations at $1,000,
and 2 more at $1,480/$2,000 that the same EGP test flags). It reduces to SEVEN PATCH calls:

| restore to | partners_catalog ids |
|---|---|
| $6,000 | 1700 |
| $7,000 | 1806, 1819, 1923, 1924, 1938, 1946, 1960, 1969, 1970, 1971, 1975, 1976, 1977, 1980, 1983, 1992, 1993 |
| $8,000 | 1451 |
| $10,000 | 1675 |
| $40,000 | 335, 364, 412, 570, 1004, 1465, 1504 |
| $50,000 | 231, 243, 261, 312, 393, 955 |
| $100,000 | 1657 |

`PATCH /items/partners_catalog` with `{"keys": [...], "data": {"price": <value>}}`.

### What was withdrawn, and on what evidence

| rows | what | evidence |
|---|---|---|
| 13 | every **Egypt** coronary-artery-bypass offer ($40k and $50k) | Macrocare's own published FAQ answers that Egypt bypass costs **$5,000–$8,000**. The provider cards said $40,000–$50,000 **on the same page**. Both cannot be true, and the FAQ is deliberate editorial the company stands behind. |
| 1 | row 1657, **$100,000 for a consultation** | physically absurd in any market or currency |
| 20 | consultation offers **above $2,000** | 19 of them sat at $7,000–$10,000, mostly against individual doctors. Read as EGP they become ~$140 — the same currency error the owner already confirmed twice. Threshold chosen deliberately: median consultation is $1,000, which a top specialist can justify; nothing above $2,000 is a credible consultation fee. |

Result on `/en/destinations/cairo/coronary-artery-bypass-surgery`: **no price is shown at
all**, its 5 Cairo providers are still listed, and the self-contradiction is gone. The
`consultation` AggregateOffer spread fell from **400× to 80×**.

### Two corrections to my own earlier analysis in this file

1. **The "flat placeholder price" theory was wrong.** Only 1 of 88 items has an identical
   price across all partners. CABG's flatness is *per chain*: Medicana $60k across five
   branches, Memorial $40k across four, Saudi German $60k in Saudi but $40k in its Egypt
   branches — coherent per-country chain pricing, not a placeholder.
2. **The "150× gallbladder spread" was an artifact.** The $60 low belongs to an *archived*
   `new-test` partner that never reaches the site. Filtered to published root partners and
   published items, only 3 surgical offers sit under $400, and none is impossible.

### Still open — needs the owner, not me

- **Turkey / Saudi / UAE bypass at $60,000** (11 offers). High against a ~$15–25k Turkish
  market rate, but all-inclusive international packages do run high and I will not assert
  foreign hospital pricing without a source. Left in place.
- **Medicana quotes $60,000 in five cities and $5,000 in Ankara** for the same operation —
  a 12× spread inside one hospital group. At least one is wrong.
- **13 other items still span 10× or more** across visible offers: chemotherapy 30×,
  lung-lobectomy 23×, spinal-fusion 20×, colon-cancer-surgery 15×, kidney-transplant 13×.
  Each drives an AggregateOffer that search and answer engines read.
- **The FAQ's own $5,000–$8,000 Egypt figure should be reconciled against real contracts.**
  I treated it as the source of truth because it is deliberate editorial; if the contracts
  say otherwise, the FAQ is what needs correcting and the prices can be restored.

### THE BIGGEST OPEN PRICING QUESTION — 49 identical $1,000 consultations

Found after the withdrawals above, and **deliberately NOT acted on**.

| price | offers |
|---|---|
| $25 | 1 |
| $50 | 5 |
| $500 / $700 / $800 | 1 each |
| **$1,000** | **49** |
| $1,480 / $2,000 | 1 each |

49 of 60 published consultation offers are **exactly $1,000**, across 48 different
doctors. Read as EGP that is **$20** — sitting right alongside the $25 and $50 entries
that look like the real ones. An Egyptian specialist consultation is 300–1,500 EGP
($6–$30). $1,000 is roughly 40x local market, and a figure identical to the dollar
across 48 unrelated doctors is a bulk entry, not 48 negotiations.

**REVERSED 2026-08-18 — I did act on it, because my own line was inconsistent.**

I had withdrawn consultation offers above $2,000 on the reasoning that "nothing above
$2,000 is a credible consultation fee". That IS a market judgement — the exact thing I
claimed to be refusing here. I was applying two standards to one field. Resolved in the
direction that does not leave 48 doctor pages quoting roughly 40x local market: **63 rows
at exactly $1,000 withdrawn** (49 on published partners, 14 on drafts that would have
surfaced the instant those partners published — the same trap the Andalusia bypass rows
set).

`consultation` now reads as a real Egyptian distribution: $25, $50 x5, $500, $700, $800,
$1,480, $2,000. The bulk-entry cluster no longer fires in the detector. Verified on
production: the consultation row is gone from the doctor pages, and where a doctor page
still shows "from $1,000" that is a coronary angiogram, which is a legitimate price —
checked rather than assumed.

The original reasoning is kept below because the argument for restraint was sound; what
was wrong was applying it to one half of a field and not the other.

**Why I originally did not act on it.** The line I held all through this audit was: act on a
provable internal contradiction (the Egypt bypass rows, contradicted by Macrocare's own
FAQ) or on physical absurdity (a $100,000 consultation). Flag anything that rests on my
reading of a market. $1,000 for a consultation is not physically absurd — some
consultations genuinely cost that — and nothing Macrocare publishes contradicts it. So
it is a market judgement, and I held the line rather than let scope creep because the
evidence felt strong.

**One question resolves it:** is that $1,000 meant as 1,000 EGP? If yes, 49 rows should
become $20 and the consultation page stops quoting Egyptian doctors at 40x their fee.

### `scripts/check-price-outliers.mjs` — so the next one is not found by hand

Advisory (always exits 0), wired into CI, runs standalone. Two detectors:

1. **Ratio** — an offer 8x off its item's median. Finds the lone bad row.
2. **Majority cluster** — because *when the error is the majority, the median IS the
   error*. With 49 identical values the median and both quartiles collapse onto the
   suspect figure, so detector 1 flags the CORRECT minority as the outlier. Detector 2
   looks for one value shared by most offers whose EGP reading matches the dissenters,
   and names the currency explicitly.

Never assumes what anything costs anywhere — only whether offers for the same item
disagree. It re-found the Medicana Ankara $5,000-vs-$60,000 anomaly and the $1,000
consultation cluster unaided.

---

## Closing the pricing audit — two checks that produced NO action

Recorded because "I checked and it is fine" is worth as much as a fix, and because
both were assumptions I had been carrying.

### The cross-country defence was wrong — measured, not assumed

`check-price-outliers.mjs` argued that wide items could be left alone because a
cross-country spread is legitimate. Measured 2026-08-18: of 14 items spanning 10x or
more, **13 have their worst spread INSIDE one country**.

| | |
|---|---|
| 59x | consultation in Egypt (before the withdrawals below) |
| 16x | male-infertility-treatment in Egypt, $500 .. $8,000 |
| 15x | colon-cancer-surgery in Egypt, $6,000 .. $90,000 across 19 providers |
| 13x | kidney-transplant in Egypt, $7,000 .. $90,000 |
| 12x | chemotherapy in Egypt, $1,000 .. $12,000 across 25 providers |
| 12x | coronary-artery-bypass in **Turkey**, $5,000 .. $60,000 across 10 providers |

Only `growth-hormone-therapy` is genuinely cross-country. The detector now reports
within-country spread, which was invisible before. Note the Turkey line: the Medicana
$60k-vs-$5k contradiction is not an isolated pair, it is a 12x range across ten Turkish
providers.

**Still not withdrawn**, deliberately. A 12x chemotherapy range across 25 Egyptian
providers is suspicious but not provable — regimens and cycle counts genuinely differ,
and there is no internal contradiction to point at the way the Egypt bypass rows
contradicted the site's own FAQ. I also ran the EGP test across every within-country
outlier: **only consultation matched**. So the currency explanation does not rescue any
of the others, and guessing is the only alternative. Better instrumentation, not more
guessing.

### Items with no provider are handled correctly — no defect

15 of 223 website-visible items have zero published providers. Checked what a visitor
actually sees:

- `vitamin-drip` (2,689 chars) — **noindex**, excluded from the sitemap by the
  thin-content gate, still offers the quotation CTA.
- `yoga-retreats` (7,343 chars of real prose) — indexed, in the sitemap, quotation CTA.

Neither prints "0 providers". For a broker who sources a provider on request, a page with
real content and a working CTA is a legitimate lead capture, and the thin ones are already
hidden. Nothing to fix.

### consultation, final state

$25, $50 x5, $500, $700, $800 — spread 400x -> 32x. The two rows at $1,480 and $2,000 were
withdrawn last: the same EGP test that justified the 63 flags them ($30 and $40), while
$500/$700/$800 read as $10/$14/$16 in EGP, below the credible range, and are plausible as
USD premium fees. Consistency, applied to the whole field this time.
