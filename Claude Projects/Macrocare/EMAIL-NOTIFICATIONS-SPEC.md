# Email notifications — applied

_Applied 2026-08-03 to live Directus (`dashboard.macro.care`) and to `main`. This file was
the spec; it's now the record of what changed. Re-running
`macrocare-next/scripts/directus-email-fix.py --check` shows everything already in place._

## How lead emails work

There is **no mail code in `macrocare-next`**. Every notification is a Directus Flow on
`inbox` / `items.create`:

| Flow | ID | Sends |
|---|---|---|
| `[Inbox] 1- Send Email if new form filled` | `eba7ed0f-…` | Internal "new lead" email to `preferences.emails` |
| `[Inbox] Patient Acknowledgement` | `8a0b2d0f-…` | "We've received your request" to the lead |

Both now run `condition/read → build_*_email (Run Script) → send_*`. The script builds the
subject and body; the mail operation just sends `{{build_*_email.subject}}` / `.body`.

The site sends six `form` values: `request_quotation`, `treatment_quotation`, `book_partner`,
`contact_us`, `contact_sales`, `join_partner`.

---

## 1. Acknowledgement was English + Arabic for all nine locales ✅ fixed

`inbox.locale` (string, nullable, dropdown of the 9 app locales) now exists, and
`/api/inbox` fills it by resolving the visitor's language server-side from the request
(Referer path → `NEXT_LOCALE` cookie). No form component was touched, so every current and
future form is covered.

The acknowledgement flow branches on it and falls back to English for old rows and unknown
values. Verified across all 9 locales plus null and a bogus value, by running the deployed
script in Node.

Note the route retries once without `locale` if the field is ever missing — so the code and
the CMS can never get out of step.

## 2. Internal email omitted everything the sales team needs ✅ fixed

It used to carry only name, phone, email, `form`, country/nationality and message. A
`treatment_quotation` submitted from a partner page arrived naming neither the treatment nor
the provider.

It now includes, omitting whatever is empty: form type, name, phone, email,
country/nationality, **language**, reference code, **provider** (as a dashboard link),
**destination** (link), **treatments selected** (count), specialties (count), **medical
records attached** (count), **when** they want treatment (`This month`, not `this_month`),
consultation wanted, companion, accommodation and travel preference (links), preferred
contact methods and times, partner-application fields, the message, a WhatsApp reply link and
a link to the record.

Relational fields arrive as bare ids in the trigger payload, so they render as
"open record" links rather than raw uuids.

## 3. One subject line for six form types ✅ fixed

Now `Treatment quotation from Maria Rossi — please follow up`, `Partner signup from …`, etc.

## 4. `join_partner` missing from the `form` enum ✅ fixed

The site has always sent it; it just wasn't in the dropdown, so those rows showed as an
unmatched raw value in the admin UI.

---

## Still open — your call

**The short and the long quotation form both claim to be `request_quotation`.**
`RequestQuotationForm.jsx:108` (home, ~6 fields) and `RequestQuotationMainPage.jsx:369`
(full page, ~20 fields) send the same value with payloads differing by ~14 fields. This no
longer breaks the email — the template renders whatever is present and skips the rest — but
the two are still indistinguishable in reporting. Splitting them means giving the short form
its own `form` value, which is safe now that the template is field-driven, but it will change
how existing dashboards and filters group leads. Left alone deliberately.

**`is_it_join_partner_if_not_resume` is orphaned in the internal-email flow.** The condition
exists and is meant to skip partner signups, but nothing points to it and it points to
nothing — the flow's entry is `read_contact_emails`. So partner signups *do* generate a "new
lead" email today. **This predates these changes** (confirmed against the pre-change backup)
and I left the routing alone, because reconnecting it would silently stop those
notifications, which your team may be relying on. The email at least now says
"Partner signup" in the subject. Reconnect it if that's the intent.

**One live test still outstanding.** Everything is verified by running the deployed scripts
against realistic payloads, but nothing has actually been submitted end-to-end, because that
sends a real email to your team's inbox. Say the word and I'll submit one clearly-marked test
lead and confirm both emails arrive correctly.
