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

## New since the home-delivery pages shipped

`care-hub` lists **home nursing at $20,000** — its only priced offering, entered manually, with
no unit stated. It was effectively invisible before (nothing advertised `/destinations/cairo/
home-nursing`), and it is now reachable at `/en/at-home/cairo/home-nursing`, where it appears as
that provider's price and as `lowPrice` in the page's structured data.

It is NOT obviously wrong — twenty thousand dollars is plausible for a long-term, round-the-clock
home-nursing package, and implausible for a single visit. Only whoever entered it knows which it
is. Two things follow:

- If it is a **package**, say so in the offering (a unit or a note), because a patient reading
  "from $20,000" for home nursing will assume a visit and leave.
- If it is an **EGP amount**, correct it to USD — see the contract above.

The city hub deliberately does **not** headline this figure: a hub now shows a "starting from"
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
