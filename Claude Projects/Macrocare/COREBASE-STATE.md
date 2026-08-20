# Corebase / Frontbase / Macrocare — where things stand

One page, kept current, so a new session can pick up without re-deriving anything.

## The three things

| | what it is | repo |
|---|---|---|
| **Corebase** | Organizational operating system. A fixed kernel; verticals are data. | `corebase/` |
| **Frontbase** | Neutral front base. Renders whatever a Corebase instance describes. | `frontbase/` |
| **Macrocare** | The first use case: a healthcare pack + content + a web channel. | data, not code |

## The rule everything is measured against

> An organization using Corebase must not need to create any hardcoded collection
> or Flow in Directus. It interacts with Corebase.

`corebase/scripts/check-no-schema-per-domain.mjs` enforces it. The kernel is **24
collections and never more**; `install-pack.mjs` counts them before and after and
refuses to report success if the number moves.

Currently: healthcare (16 types) + logistics (8 types), **24 → 24**, 0 Flows.

## Kernel shape

```
Definition   cb_types cb_attributes cb_relation_types cb_lifecycles
             cb_actions cb_policies cb_authorities
Reality      cb_entities cb_entity_translations cb_relations
             cb_events cb_evidence cb_media
Runtime      cb_intents cb_affordances cb_decisions cb_executions cb_outcomes
Organization cb_contexts cb_identities cb_memberships
Channels     cb_channels cb_placements
i18n         cb_languages
```

Folders mirror Directus's own System Collections: **Corebase** (hidden, starts
collapsed), **Domain** and **Channels** (visible). The split is decided by one
question — does an operator open this to do their job?

## Build order

```bash
cd corebase
node scripts/apply-kernel.mjs           # 24 collections
node scripts/install-pack.mjs healthcare
node scripts/install-pack.mjs logistics
node scripts/seed-instance.mjs          # locales, context, channels
node scripts/configure-access.mjs       # public read, type-aware
node scripts/apply-topology.mjs         # folders — must run LAST
DIRECTUS_SOURCE_TOKEN=… node scripts/ingest-macrocare.mjs
DIRECTUS_SOURCE_TOKEN=… node scripts/ingest-media.mjs
DIRECTUS_SOURCE_TOKEN=… node scripts/seed-curation.mjs
```

Always with `NODE_OPTIONS=--dns-result-order=ipv6first` — one of the source's
Cloudflare edge IPs refuses TCP from this machine and burns ~22s per connect.

## Gates — all green

```
corebase   check-no-schema-per-domain    the kernel does not grow per vertical
           test-runtime                  12 checks, 2 verticals, no branch
           install-pack (x2)             idempotent, 24 -> 24
           apply-topology                every collection placed
frontbase  neutrality                    every addressable type in every pack routes
           access                        both directions; plants a published enquiry
           macrocare                     real content, slug/title coherence
           render                        content, not status codes
```

## Load-bearing decisions

**`cb_types.public_read` is not `addressable`.** One entity table holds a
treatment and a patient enquiry. An offering has no URL and must be public; an
enquiry has no URL and must never be. The public filter is
`status = published AND type.public_read = true`, and the access test plants a
**published** enquiry to prove it — checking an empty table passes vacuously.

**A join is inferred, not declared.** A type whose nature is `agreement` and
which points at two or more others is a join (offering: provider↔treatment;
quote: carrier↔shipment). Frontbase hops through it automatically, carrying the
join's attributes to the card. Without this a treatment page shows 24 unclickable
rows and no providers.

**An affordance is a proposal, not a permit.** It carries the reality version it
was computed against; execution re-reads and rejects a stale one. Authority never
overrides a prohibitive policy — full authority still cannot publish an invented
price.

**Curation states its provenance.** `featured_destinations` is TRANSFERRED from a
real editorial choice in the source; `featured_treatments`/`featured_providers`
are DERIVED from what providers actually offer — a real signal nobody chose, so a
starting order. `hero` is left empty: a hero is a message, not a ranking.

## Known gaps, named

- **Clinical prose is missing.** `catalog.overview/symptoms/diagnosis` are 403 to
  every token. The text is published on macro.care and recoverable from the
  public pages. Generating replacement clinical text would be fabrication on a
  medical page.
- **Three provider fields unreadable**: `phone_number`, `site_url`, `featured`.
  Left out rather than invented.
- **Execution is not wired.** `computeAffordances` is exercised and correct;
  nothing yet writes `cb_executions`/`cb_outcomes` transactionally with
  revalidation. The staleness fingerprint exists and is tested.
- **`cb_evidence` and `cb_availability` are empty by design** — the source's
  `accreditations` table has 0 rows; availability is a commerce concern.
- **No mobile/POS Frontbase surface yet.** The resolver is surface-agnostic; only
  the web renderer exists.

## Re-running the migration discards curation

`ingest-macrocare.mjs` clears entities, and placements point at entities. Correct
while the source is authoritative; wrong the moment an editor curates in
Corebase. That is the cutover line.
