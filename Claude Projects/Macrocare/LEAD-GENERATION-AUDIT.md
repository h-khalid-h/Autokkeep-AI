# Macrocare — lead generation & submission audit

_2026-08-03. Based on all **1,962 rows** in the live `inbox` collection plus a full read of every
form, API route and Directus flow in the lead path. Everything marked ✅ is shipped._

## The pipeline as it actually is

Seven components create leads, all through `POST /api/inbox` → Directus `inbox` → two flows
(internal notification + patient acknowledgement).

| Form | Component | Leads | % |
|---|---|---|---|
| `book_partner` | `BookNow` on partner pages | 955 | 49% |
| `contact_us` | `Contact` (sitewide section) | 653 | 33% |
| `request_quotation` | home hero form + `/request-quotation` page | 306 | 16% |
| `whatsapp_floating` / `contact_whatsapp` | `LeadCaptureModal` | 40 | 2% |
| `contact_sales` | partner pricing modal | 5 | — |
| `treatment_quotation` | `BookNow` with a treatment | 3 | — |
| `join_partner` | `/request-join-partner` | — | separate flow |

Volume is healthy and growing: 21 leads in Jul 2025 → **259 in Jul 2026**.

---

## What I found, and what I did

### 1. Two of the three main forms never captured an email address ✅ fixed

- `contact_us`: **0%** of 653 leads have an email. The payload never included the field.
- home `request_quotation`: **6.5%** of 306.

The consequence is not cosmetic. The Directus acknowledgement flow keys on `email`, so
**roughly 40% of recent leads received no acknowledgement at all** — including every single
contact-form lead. The nine-language acknowledgement was unreachable for them.

Both forms now offer an email field, deliberately **optional** and explained ("so we can send
you a confirmation and your quotation"), so it adds no friction to the highest-volume forms.
Validated on input, blocks submit only if what's typed is malformed.

### 2. Nothing recorded where any lead came from ✅ fixed

No campaign, no landing page, not even the page the form sat on. `LeadCaptureModal` crammed a
URL into the free-text `message`; nothing else recorded anything. **"Optimise lead generation"
was literally unmeasurable** — there was no way to tell which treatment page, which city page or
which ad produces business, so there was nothing to optimise toward.

New `inbox.source_url` and `inbox.utm`, both filled automatically. Design decisions worth knowing:

- **Captured in middleware, not in the forms.** The landing request is the only moment the
  `utm_*` parameters exist; by the time a visitor reaches a form they're usually several pages
  deep and the query is long gone.
- **First touch, not last.** The cookie is written only if absent, so the campaign that
  introduced someone to Macrocare gets the credit, not whatever they clicked on the way back.
- **90-day window** — a medical-tourism decision takes weeks, not a session.
- Central, so every current *and future* form is covered without being touched, and a client
  can't forge it. `httpOnly`, size-bounded, campaign identifiers only — no personal data. The
  stored `source_url` is path-only, never the query string, which can carry personal data.
- The internal lead email now shows submitting page, campaign, Google/Meta click ids, referrer
  and first landing page.

### 3. A third of conversions were invisible to Google Analytics ✅ fixed

The home quotation form (~15% of all leads) and the partner sales modal fired no `generate_lead`
event, so GA could not attribute them at all — the channel data you'd use to allocate budget was
missing exactly where volume was highest. Both now fire.

### 4. Enum drift between the platform and the CMS ✅ fixed

- `form` never listed `whatsapp_floating` or `contact_whatsapp`, which the platform writes
  (40 rows). They showed as unmatched raw values in the admin UI and in reporting; the internal
  email would have printed `whatsapp_floating` verbatim. Both added and labelled.
- `status` never listed `archived`, already used by **177 rows**.

### 5. Lead loss can no longer happen through a missing CMS column ✅ fixed

The API adds three fields the forms don't send (`locale`, `source_url`, `utm`). Directus rejects
an item containing an unknown field, so any of them missing would break *every* submission. The
route now drops the offending field and retries — narrowly, only for that error class, so real
validation failures still surface.

---

### 6. The abandoned quotation form now produces leads ✅ shipped

The `/request-quotation` form captures contact details in **step 1** and sends nothing until
**step 6**. Everyone who left in between produced nothing at all, despite having already handed
over their name and phone number. That is where its volume went — 21 leads in 13 months against
~285 from the six-field home form.

If the visitor leaves after contact details exist and before submitting, the partial is now sent
with `navigator.sendBeacon` (the only transport browsers honour during unload) and filed as
`initial`, an existing status value, so sales can see this person never finished and needs a
different opening line.

Guarded so it can't make things worse: at most one per session (tab-switching would otherwise
manufacture a lead every time), never after a real submission, and never for a name with no
phone and no email — that's noise in the queue, not a lead.

### 7. The public lead endpoint no longer forwards whatever it's handed ✅ shipped

`/api/inbox` is unauthenticated and writes with a **privileged Directus token**, but accepted any
JSON object carrying a `form` string. Anyone could invent form values, write 100 kB into a name,
or set fields no form uses — all landing in the sales queue as real leads. Now: known form types
only, per-field length caps, parseable email, dialable phone.

Two deliberate non-decisions worth recording:

- **Phone-or-email is not required**, though it was the obvious rule. ~5% of genuine recent leads
  arrive with neither, so rejecting them would turn a weak lead into no lead plus an error
  message for a real patient. Requiring contact details is the client's job.
- **No honeypot.** Every form posts a hand-built JSON payload rather than the DOM, so a hidden
  input could never reach this endpoint — it could only ever be dead code — and 1,962 leads show
  no junk pattern. Rate limiting and shape rules are the controls that apply.

### 8. Funnel visibility ✅ shipped

`form_step` now fires per step of the quotation form. Only `generate_lead` was tracked, so the
drop-off between the six steps — exactly the thing that needs optimising — was invisible.

### 9. The funnel was inverted: high-intent pages routed to the worst form ✅ shipped

Mapping every page type against its lead path turned up the biggest product problem in the
pipeline.

The programmatic **treatment × destination** pages — built to capture *"cost of X in Y"*, the most
commercially valuable query class this site has — offered exactly one CTA: a link to
`/request-quotation`, the six-step ~20-field form that produced **21 leads in 13 months**.
Meanwhile the four-field `BookNow` modal, sitting on partner pages, produced **49% of every lead
the platform has ever received**.

The pages engineered for high-intent traffic were handing visitors to the form least likely to
convert them, and the form that actually converts wasn't there.

| Page type | Lead path before | After |
|---|---|---|
| treatment × destination | link → 6-step form | **modal in place** (+ link as secondary) |
| destination detail | link → 6-step form | **modal in place** (+ link as secondary) |
| treatment detail | BookNow modal | unchanged ✔ |
| partner detail | BookNow modal | unchanged ✔ |
| `/treatments`, `/partners`, `/blog` listings | **nothing at all** | **shared CTA band** — see §12 |

`BookNow` also gained a `destinationId`, so a city-page enquiry now carries the city. That's the
difference between *"someone wants a knee replacement"* and *"someone wants a knee replacement in
Istanbul"*.

### 10. Two live form values would have been rejected by my own allowlist ✅ fixed

`book_general` (BookNow rendered with no partner or treatment) and `hero_whatsapp` (the homepage
hero WhatsApp button) are emitted by live code but were in **neither** the CMS enum nor the
allowlist I added in the previous pass. Both are now registered in both places.

That was a self-inflicted near-miss — the failure mode is silent, since the forms only show a
generic toast — so it's now impossible to repeat: `tests/formValues.test.js` scans the source for
every value that can reach `/api/inbox` and fails if one is missing from the allowlist.

### 11. The app-download popup covered the lead form ✅ fixed

Found while testing the modal: the popup fires on a bare 60-second timer, so it opened **on top of
the open quotation form and covered the Send button** — losing the very lead it interrupted. It
now waits while any modal is open (retrying rather than being dropped) and stops asking for the
rest of the session once declined.

### 12. Three high-traffic listings had no lead path at all ✅ shipped

`/treatments`, `/partners` and `/blog` are exactly where someone is actively shopping — and they
offered no CTA, no form, nothing. A visitor who didn't find the precise thing they wanted simply
left. A shared `LeadCTABand` now opens the same four-field modal on all three. Verified on
`/en/treatments` and in Arabic RTL on `/ar/partners` (mirrored layout, flipped arrow).

### 13. The quotation success screen offered no way to reach anyone ✅ shipped

It was purely an app-download pitch. But **over 40% of leads arrive with no email address**, so
for them the app was the *only* channel on offer at the exact moment their intent is highest.
Added a WhatsApp route to the care team, matching what the contact-form success screen already
does. The app promo is untouched.

⚠️ **One claim on that screen I did not change and can't verify:** *"Your quote will be ready in
just 5 minutes."* The inbox data doesn't support it — 981 leads sit at `pending` and 4 have ever
reached `completed` — but I can't rule out that the app generates an automated quote. If it
doesn't, that's a service promise the operation can't keep, made at the moment of highest
expectation. Worth your confirmation either way.

### 14. Form errors were invisible to screen readers ✅ fixed

`BookNow` — the highest-volume form on the site — rendered its four validation errors as plain
paragraphs with no role, and its inputs carried no `aria-invalid` or `aria-describedby`. A blind
user got no indication of what was wrong, or that anything was. Now wired properly.
`LeadCaptureModal`'s hand-rolled phone error had the same gap (its other fields use the shared
`Input`, which was already correct).

### 15. Privacy notice at the point of collection ✅ shipped

These forms collect health information from visitors in nine locales, five of them EU markets.
GDPR expects people to be told how their data is used *where it's collected*, not only in a
footer link. `LeadCaptureModal` and the contact form already had a version of this;
**`BookNow` — 49% of all leads — had nothing**, and neither did the home hero form. Both now show
it with a link to the policy, via a shared component so the copies can't drift.

### 16. Attribution was being silently thrown away ✅ fixed — found by the live test

I submitted one real lead end to end and read the row back. `locale`, `source_url` and `utm` all
came back **null**, despite the API sending them and the fields existing.

Creating a Directus field is only half the job: **permissions are per-field**, and a
create-permission that lists its fields explicitly does not pick up new ones. Both public/app
create-policies list 35 lead fields each; neither included the three new ones. Directus rejected
the payload, and the API's own safety retry then dropped the offending field and saved the lead
without it — working exactly as designed, so no lead was ever at risk, but every scrap of
attribution was being discarded.

Nothing in code review, the type system or the build would have caught this. Only a real
submission read back from the database did. **This is the single best argument for the live
test** I'd been deferring.

Fixed and re-verified: the lead now stores `locale: "de"`, its `source_url`, and the full `utm`
object with campaign and landing page. The grant is in the versioned script and only touches
permissions that already carry the lead fields, so no policy is widened beyond what it allows.

### 17. "Your quote will be ready in just 5 minutes" ✅ removed

I checked for an automated quote pipeline first: `bookings` is a separate and genuinely healthy
funnel (208 rows, 70 completed), but web leads are not — 981 `pending`, 4 ever `completed`. The
promise was being made at the moment of highest expectation and not kept. Replaced with what
actually happens, matching the acknowledgement email the lead receives moments later. Put a time
commitment back when there's an SLA behind it.

### 18. Step 1 of the quotation form no longer depends on hydration to exist ✅ fixed

`isLoading` started `true` and was only cleared inside a mount effect, so the server rendered a
spinner and nothing else. Any hydration failure — a chunk that fails to load, an extension
blocking a script, a JS error elsewhere on the page — left the visitor staring at a spinner where
the form should be, with no message and no way forward. Nothing there is async; the effect only
reads localStorage to prefill. It now renders immediately.

### 19. Funnel instrumentation completed ✅ shipped

The contact form and home hero form now emit `form_step` too, so drop-off is measurable on all
three multi-step forms.

The allowlist guard from §10 promptly caught a mistake of my own: I'd labelled a step event
`form: 'request_quotation_home'`, which isn't a real form value. GA now groups by the true form
value with a separate `variant`.

### Checked and deliberately not changed

- **Production speed on the money pages is healthy** — TTFB 0.51s home, 0.74s per-city, 0.76s
  treatment detail, full load ~1.2s. No performance work needed on the lead path.
- **A 403 on partner reviews in local dev** is an artifact of my `.env` having no Directus token;
  production renders the section correctly. Not a bug.

---

## Analysis you should act on (no code change made)

**Confirm or fix the "quote ready in 5 minutes" promise** on the quotation success screen — see
§13. It's the one claim in the lead path I found but didn't touch, because only you know whether
the app delivers it.

**A correction to a scary-looking number:** 48.6% of all rows have neither email nor phone. That
is **legacy, not live** — every month before 2026-02 is 0% contactable and every month since is
94–100%. Something purged or never migrated contact details on the first ~700 rows. Worth
knowing before anyone reports "half our leads are unreachable"; it's true of the archive, not of
today's pipeline.

**The elaborate quotation page is still a conversion sink** — abandonment rescue (§6) recovers
the lost leads, but doesn't fix the underlying form. It collects ~20 fields across six steps and
produced **21 leads in 13 months**, about 1% of volume, against ~285 from the 6-field home form.
The rich fields (`country_of_residence`, `nationality`, `treatment_date`, `has_companion`,
`accommodation`, `travel_preference`, `preferred_contact_*`) each sit at ~1% completeness
platform-wide as a direct result. The data is worth having; asking for all of it before creating
the lead is what costs submissions. The structural fix is to submit after step 1 and collect the
rest afterwards — a bigger change I'd want your sign-off on, since it changes when the
acknowledgement and sales notification fire.

**Step 1 of the quotation form has a hard dependency with no error state.** While testing I
pointed the app at a stubbed backend and step 1 never rendered at all — just an infinite
spinner, no message, no fallback. In production that means a backend hiccup silently kills the
entire quotation funnel with no signal to the user or to you. Worth a timeout and an error state.

**981 leads are `pending` and 453 are `cancelled`** — 73% of all leads never progressed, and
only 4 ever reached `completed`. Either the status field isn't being maintained, or there's a
follow-up backlog. Both are worth knowing; neither is a code problem. The `[Inbox] Weekly
Follow-up Digest` flow exists — check that it's reaching the right people.

**106 people submitted more than once; one submitted 21 times.** 151 rows (7.7%) are repeat
submissions. Some is genuine re-engagement, some is duplicate effort for whoever works the
queue. A dedupe view keyed on phone/email in Directus would pay for itself; the rate limit
(10/min per IP) is already adequate against bursts.

**`is_it_join_partner_if_not_resume` is orphaned** in the internal-email flow, so partner
signups generate a patient-lead email. Predates all of this; left alone deliberately because
reconnecting it would silently stop those notifications.

---

## How this was verified

Most of the work was proven against a local proxy that passes every request through to the real
Directus **except writes to `/items/inbox`**, which it records instead of forwarding — a full
end-to-end run with no production writes and no emails.

Then one real lead, submitted end to end and read back from the database. That is what found
§16, and nothing short of it would have.

Confirmed:

- A submission stores `locale` derived from the Referer, its `source_url`, and the full campaign
  object — verified in the live row, not just in the request.
- The attribution cookie is written on a campaign landing, is **not** overwritten by a later
  different campaign, and is **not** created on plain navigation.
- An abandonment beacon arrives as `status: initial`, with a client-supplied
  `status: "completed"` correctly stripped first.
- Unknown form types and malformed emails are refused with 400.
- The high-intent modal submits `treatment_quotation` carrying both catalog and destination ids.
- 137 unit tests, including a guard that scans the source for form values the API would reject.

Both verification rows (`L-260820`, `L-260821`) are marked `cancelled` so nobody works them.

### Still open

The contact form's new email field is confirmed rendering in the live DOM. The home form's field
is the same component and pattern and compiles, but I never got it on screen — its multi-step
flow resisted synthetic input in the automated browser. Worth a 10-second manual look.

I did not open the two verification emails, so the templates are proven by running the deployed
scripts against realistic payloads rather than by reading what landed in your inbox. Worth a
glance at `L-260821` in your mail.
