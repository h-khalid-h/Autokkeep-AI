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

So the pricing data is broadly trustworthy: the large figures belong to genuinely expensive
international surgery. Exactly one row does not survive the test.

## OPEN — needs your answer, one row

`non-surgical-skin-tightening` at **Memorial Bahçelievler (Istanbul)** is listed at **$150,000**.
No such procedure costs that anywhere — a surgical facelift is $10–20k. It is certainly not USD.
I did not convert it, because two readings are both plausible and they differ by ~50%:

- **150,000 EGP → ≈ $3,000**
- **150,000 TRY → ≈ $4,400**  ← more likely for an Istanbul hospital

Tell me which, and I will correct it the same way (converted at the anchored rate, provenance on
the row). It is live and visible to visitors today.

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
