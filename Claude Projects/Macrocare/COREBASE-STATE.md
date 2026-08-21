# Corebase / Frontbase / Macrocare — where things stand

One page, kept current, so a new session can pick up without re-deriving anything.

## The three things

| | what it is | repo |
|---|---|---|
| **Corebase** | Organizational operating system. A fixed kernel; verticals are data. | `corebase/` |
| **Frontbase** | Neutral front base. Renders whatever a Corebase instance describes. | `frontbase/` |
| **Macrocare** | The first use case: a healthcare pack + content + a web channel. | data, not code |

## Conformance — the number that replaced opinion

`corebase/scripts/check-conformance.mjs` checks the live instance against the
primitive set the design record freezes (v0.1–v1.4), naming the section that
froze each one. Run it before believing any claim of completeness.

Its first run reported **6 missing, 9 empty** against a kernel that had been
called complete. Now: **32 primitives, 0 missing, 0 empty, 31 collections.**

A primitive is conformant when the kernel can represent it AND something
exercises it. A declared-and-unused primitive is a failure, not a placeholder.
The five runtime primitives are exempt from the row-count test because they are
transient by design — an affordance expires — and each names the test that
exercises it, with the checker verifying that file exists.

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
             cb_events cb_evidence cb_media cb_projections
Federation   cb_source_records cb_mappings cb_reconciliations
Runtime      cb_intents cb_affordances cb_decisions cb_executions cb_outcomes
Organization cb_contexts cb_identities cb_identifiers cb_memberships
             cb_delegations
Learning     cb_memory
Channels     cb_channels cb_placements
i18n         cb_languages
```

**A source record is not reality.** Ingestion writes the row verbatim to
`cb_source_records`, records why Corebase believes it in `cb_evidence`, and
records that it learned it in `cb_events`. `cb_mappings` declares authority **per
attribute**, because a CRM may own a name while finance owns a credit limit.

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
node scripts/build-projections.mjs      # after ANY ingest
node scripts/derive-reality.mjs         # identifiers, reconciliations, agency, memory
```

**Order matters and re-ingestion is destructive.** `ingest-macrocare.mjs` wipes
and reloads entities with new ids, which orphans everything keyed to them:
projections go stale (memory then derives nothing), media links vanish, and
placements are cleared. After any ingest, re-run projections, media, curation and
derive-reality — the conformance gate is what catches it if you forget.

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
- **Five reconciliations are OPEN.** Providers whose stated governorate
  contradicts their district's parent. Deliberately unresolved: choosing either
  silently publishes a provider in the wrong city. Needs a fix in the source.
  Three further known cases reference districts outside the ingested set.
- **159 procedures have too few priced offers to learn from.** Memory refuses a
  sample under ten.
- **No native client consumes the JSON surface in production.** The Flutter app
  is wired and analyses clean (0 errors, 0 warnings) but has never been run —
  no Flutter toolchain here beyond Docker analysis.
- **`hero` slot is deliberately empty.** A hero is a message, not a ranking.

## Re-running the migration discards curation

`ingest-macrocare.mjs` clears entities, and placements point at entities. Correct
while the source is authoritative; wrong the moment an editor curates in
Corebase. That is the cutover line.
