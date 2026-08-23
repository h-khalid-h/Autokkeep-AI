# Corebase / Frontbase / Macrocare — where things stand

One page, kept current, so a new session can pick up without re-deriving anything.

## FROM-SCRATCH REBUILD IN PROGRESS — core/DESIGN.md is the root document

The owner directed a full reinvention (2026-08-22). Read corebase/core/DESIGN.md
INCLUDING its "Amendments, round 1" before touching anything. State: migration
runner + 0001 (identity spine, kind/field/relation registries, transition state
machine) written, validated in rolled-back transactions, NOT yet applied.
Amendments folded from the recovered design panel (4 of 7 lenses completed
before quota; findings recovered from
subagents/workflows/wf_911585b3-304/journal.jsonl). The platform-coverage sweep
(wf_b2633522-269) died entirely on quota — resume it with
Workflow({scriptPath:".../corebase-platform-coverage-wf_b2633522-269.js",
resumeFromRunId:"wf_b2633522-269"}) to re-verify amendments 13-19, and the
design panel likewise (wf_911585b3-304) for its three unfinished lenses
(postgres, directus, search-i18n-seo). Next: 0000_teardown of v3 remnants,
apply 0001, compiler, packs, ingest-as-upsert.

## v3 IS DECIDED AND UNDER WAY — read docs/V3-TYPED-CORE.md before touching v2

Decided 2026-08-22, before production, evidence-first: **keep the spine, type
the attributes, generate the schema.** A vertical is a DECLARATION
(`packs/v3/*.mjs`); `compile-pack-v3.mjs` generates typed tables (cm_*/hc_*)
whose PK is a `cb_entities` id, with CHECKs, composite subtype FKs and chain
triggers the database enforces. Eleven enforcement proofs green; the claim is
restated as *zero hand-written collections*, and `check-v3-schema.mjs` holds it
in both directions (17 gates total now).

Stage 1 of 4 is done. Remaining, in order, each gated: (2) re-point ingestion at
the typed tables; (3) Frontbase reads them through the registry, projection path
dropped; (4) retire `attributes` JSON, `cb_projections`, the runtime ring, then
re-measure the operator surface. Until stage 2 lands, v2 ingestion and gates
keep running unchanged — the v3 tables sit empty alongside.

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

**`scripts/build.mjs` is the order.** Do not hand-run the chain from a list in a
document: this section used to carry one, and it drifted to "24 collections"
(there are 31), omitted the `common` pack entirely, and named neither
`normalize-media` nor `reconcile-asset-visibility` — both of which the build has
required for weeks. A written order that disagrees with the executable one reads
as verified and is not.

```bash
cd corebase
DIRECTUS_SOURCE_TOKEN=… FRONTBASE_INTAKE_TOKEN=… \
  NODE_OPTIONS=--dns-result-order=ipv6first node scripts/build.mjs
```

Three phases, and `build.mjs all|schema|data|checks` runs one or all:

| phase | what it does |
|---|---|
| schema | apply-kernel → seed-ontology → install-pack **common** → install-pack `$CB_PACK` → seed-instance → configure-access → apply-topology (**last** — it files what exists) |
| data | ingest-macrocare → ingest-media → normalize-media → reconcile-asset-visibility → build-projections → seed-curation → derive-reality |
| checks | the 16 gates in the table below |

**Order matters and re-ingestion is destructive.** `ingest-macrocare.mjs` wipes
and reloads entities with new ids, which orphans everything keyed to them:
projections go stale (memory then derives nothing), media links vanish, and
placements are cleared. That is why the data phase is a fixed sequence rather
than a set of independent scripts — and why running one of them by hand leaves
the instance in a state only the gates will tell you about.

`normalize-media` **must** follow `ingest-media`: ingestion re-imports the source
binaries, which undoes rasterisation, and the site then serves hundreds of
megabytes of SVG that Directus refuses to transform.

`scripts/prune-orphan-files.mjs` is separate and deliberately not in the chain —
it deletes bytes, and that should never be a side effect of a build. Run it after
a re-ingest to clear the file rows the reload stopped referencing; it reports by
default and needs `--apply` to act.

Always with `NODE_OPTIONS=--dns-result-order=ipv6first` — one of the source's
Cloudflare edge IPs refuses TCP from this machine and burns ~22s per connect.

## Gates — what actually runs

Two commands. Neither is a summary of the other, and a claim not backed by one of
them is an opinion.

```
cd corebase   && node scripts/build.mjs checks     # 16 gates
cd frontbase  && node test/run-all.mjs             # 10 test files
```

`build.mjs checks` needs `DIRECTUS_SOURCE_TOKEN` — two of its gates compare
against the source, and a gate that cannot take its measurement fails rather
than skips.

| corebase gate | what it would catch |
|---|---|
| check-no-schema-per-domain | a pack that adds a collection or a Flow |
| check-kernel-neutrality | vertical vocabulary in the kernel |
| check-scripts-runnable | a script naming a collection that does not exist |
| **check-scripts-reachable** | a script nothing in the build ever runs |
| check-conformance | a frozen primitive missing, empty, or unexercised |
| validate-pack | a pack property the kernel cannot store |
| check-projections | a stale projection, or a token that disagrees with its own key=value |
| check-media-health | a broken, unsized or untransformable image |
| reconcile-asset-visibility | an image outliving its subject's visibility |
| check-assets | an attached image that dies on the transform a page requests |
| check-representation | how many entities can actually show themselves |
| **check-media-coverage** | an image that EXISTS at source and did not arrive |
| verify | ingestion fidelity, FK enforcement, text mangling, addressability |
| prove-neutrality | a second vertical failing to work through the kernel |
| test-runtime | a runtime primitive declared and not exercised |
| test-execution | a decision that executes when it should refuse |

| frontbase test | what it would catch |
|---|---|
| source-neutrality | a vertical word compiled into the renderer (reads code, not the instance) |
| neutrality | an addressable type in any pack that does not route |
| access | an anonymous grant that should not exist; a withheld asset that serves |
| render | a page returning 200 with nothing in it |
| api | narrowing or search that is silently ignored; a model that hides what it accepts |
| channel | one binary failing to serve two channels differently |
| intake | a submission path that accepts more than it should |
| macrocare | the use case itself — real content, slug/title coherence, no invented price |
| quality | structured data, a11y, RTL, share card, machine discovery |
| **published-urls** | a URL in the sitemap that 404s, redirects, or renders empty |

The three in bold were added on 2026-08-21 because nothing was checking the
thing they check, and in every case something was already wrong: eight source
images had been lost in transit; `seed-ui-labels.mjs` was reached by no script or
document at all, so a rebuild from empty would have left every button showing a
raw key; and no gate had ever fetched a URL the sitemap publishes — which found a
temporal dead zone that had stripped the title, canonical, hreflang and og:image
off **every page on the site** while each returned 200 with a perfect body.

Verified green together on 2026-08-21: 16 corebase gates, 10 frontbase test
files, `published-urls` sampling 177 URLs across 177 (locale x page-type) strata.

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

### Cutover will need redirects, and the count is known

Frontbase does not reproduce production's URL structure exactly, and two of the
differences are worth writing down before cutover rather than discovering after:

| production | Corebase | URLs at stake |
|---|---|---|
| `/partners/{slug}` | split into `/providers`, `/doctors`, `/branches` by what the row actually is | **599** |
| `/at-home/{city}/{service}` | the same cross-cut under `/destinations/{city}/{service}` | **360** |

Neither is a capability gap — the content renders either way — but both are
indexed today, so a cutover without 301s discards roughly a thousand URLs of
accumulated ranking. The split is the right model (a hospital, a doctor and a
branch are not the same kind of thing and production conflated them), which is
exactly why the redirect map has to be built rather than avoided.

### Editorial pages — two of six, and why not the other four

Comparing Frontbase's routes against production's live sitemap found six URLs
with no Corebase type at all. The `common` pack and root mounting
(`route_prefix: '/'`) closed the capability gap; the content is a separate
question, answered per page:

| page | status | why |
|---|---|---|
| /privacy-policy | **ingested** | real copy, 7,646 chars, en-US + ar-SA |
| /terms-and-conditions | **ingested** | real copy, 22,618 chars, last updated 2026-03-11 |
| /about, /faq, /app, /join-as-partner | **not ingested** | their source collections are 403 to every token available |

Titles for the two exist in all nine locales, transcribed from the footer strings
the site already ships; bodies exist in en-US and ar-SA, and other locales fall
back to English exactly as production does today.

The four are absent rather than written, and that is the point: an About page or
an FAQ composed here would be invented copy on a company's own site, and a
fabricated FAQ about a medical service is worse than a missing one. The
capability is there the moment the copy is readable.

A third column on the same legacy row — an 8,942-character combined "Terms and
Conditions and Privacy Policy" dated December 2024 — is deliberately skipped as
superseded, and named in the ingest code so the next reader knows it was seen.

### Content gaps that are real, measured against the source (2026-08-21)

`check-media-coverage.mjs` reconciles what the source holds against what Corebase
has, which is the only way to tell a content gap from a pipeline gap. Every field
now reconciles exactly — 893 of 893 source images reach a published entity — so
what is left below is genuinely absent at source and needs a person with a
camera, not a fix:

| type | coverage | why |
|---|---|---|
| category | 38% | `categories.image` holds 14 of 37 at source |
| diagnostic / service / treatment | 56-64% | `catalog.image` holds 164 of 257 |
| area | 89% | districts carry **0** images in 55 source rows; 48 of 54 inherit their city's |

The distinction matters because it was wrong once in each direction. Three types
read 0% and were pipeline gaps — a field never ingested, and 149 destination
images already present but not counted as primary. Then eight catalog images went
missing for the opposite reason: healthy source files lost to transient errors and
excused by a comment guessing they no longer existed.

## Re-running the migration discards curation

`ingest-macrocare.mjs` clears entities, and placements point at entities. Correct
while the source is authoritative; wrong the moment an editor curates in
Corebase. That is the cutover line.
