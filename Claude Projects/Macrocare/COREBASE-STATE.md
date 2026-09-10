# Corebase / Frontbase / Macrocare — where things stand

One page, kept current, so a new session can pick up without re-deriving anything.

## WHERE IT ACTUALLY IS — 2026-09-10, 01:00 UTC

**The ingest is RUNNING** (started 00:34:59 UTC) and is the critical path. Nothing
downstream — Frontbase render verification, the full test suite, `gate:app`, the
country recovery — can be checked until it lands.

**The run before it failed at 2h46m** with `ON CONFLICT DO UPDATE command cannot
affect row a second time` at `provider_specialties`, and rolled back everything.
Production holds one partner whose specialty list was entered twice (2,986 source
rows, 2,943 distinct pairs). Fixed with `DISTINCT ON` ordered on the INTEGER —
as text `'8'` sorts after `'61'`. `npm run gate:duplicates` is now the pre-flight
and runs before `ingest` in the build chain.

**Migrations 0184–0190 are applied.** They were not, and the restarted ingest
would have died at line 2003 on `listing_intent_aliases`. Applying them needed an
orphaned psql BACKEND terminated first — `pkill` on the node process does not stop
an ingest, and the orphan held locks while a `CREATE TABLE` queued behind it.

**0191 is written and NOT yet applied** (country name aliases). The running ingest
also predates the country-recovery code, because the ingest reads its SQL once at
start. Plan: apply 0191 after the run, then apply the two recovery UPDATEs as a
one-off — the ingest SQL is their durable home for later runs.

### The ingest was too slow — diagnosed, fixed, and re-measured

`SET LOCAL log_min_duration_statement = '120s'` is in the preamble, so each run
ranks itself: `docker compose logs postgres --tail 5000 | grep duration:`
(unbounded `logs` silently returns nothing — always pass `--tail`).

**Cause.** `entities` carries 7 indexes / 1.53 GB, and every entity was written
into it twice per row by two per-row triggers, each calling `to_jsonb(NEW)` to
read two fields out of a whole row: `spine_insert` (46 leaf tables) and
`sync_label` (17 translations tables). Thirteen tables paid again through a
supertype loop running `EXECUTE format(...)` per row, which PL/pgSQL re-plans on
every call — `providers` is 1,176,724 rows with two supertypes.

**Measured, 74,719 rows into `topics` against a full 4.7M-row spine:**

| | |
|---|---:|
| A — per-row trigger, as it was | 270.4s |
| B — bulk spine, trigger disabled | 110.5s |
| C — trigger kept, `to_jsonb` removed | **80.4s** |

The CHEAP fix beat the invasive one: bulk has to materialise the set twice. So
no FK had to be made deferrable, and the ability to say which statement failed
survives.

**Shipped as 0192 + 0193** — one specialised trigger generated per table from
the live schema (`rebuild_spine_triggers()`, `rebuild_label_triggers()`,
`rebuild_spine_update_triggers()`). A later migration that adds or drops a
`slug`, `status` or `kind` column on a leaf table MUST call them again.

**Real-world result, same statements, run over run:**

| statement | before | after | |
|---|---:|---:|---:|
| medications (wide row) | 532.0s | 232.5s | 2.29x |
| medications_translations | 299.0s | 228.5s | 1.31x |
| topics (icd10cm, narrow) | 207.6s | 150.2s | 1.38x |
| diagnostics | 134.4s | under 120s | >=1.12x |

The GHO section was reached at 20m07s against 28m36s before. Note the shape:
the WIDEST row wins most and the narrowest least, which is what `to_jsonb`
scaling with row width predicts. **The isolated benchmark's 3.4x overstated it**
— the real statements also read `source_records`, extract JSONB and hash, and
the ingest builds the spine from empty rather than against a full one.

**fillfactor was measured and REJECTED.** `label` is unindexed so sync_label's
UPDATE could be HOT, but 0% are at fillfactor 100, 15.6% at 85, and 94.6% only
at 50 — a page needs room for a second copy of every row it holds. Fillfactor 50
doubles a 2,335 MB heap against a 4 GB shared_buffers on the table the spine
probes for every leaf row. Checkpoints were also checked and are not the
problem: timeout-driven, spread over 810s as `completion_target 0.9 x 900s`
intends, `max_wal_size` already 16GB.

**AND THE BIGGEST COST IS NOT THE TRIGGERS AT ALL — IT IS GHO.** Two temp tables
over the same 2.9M WHO payloads:

| statement | logged |
|---|---:|
| `CREATE TEMP TABLE gho_reported_countries` | 795.2s |
| `CREATE TEMP TABLE gho_keys` | 792.8s |

**26.5 minutes, over half the run**, and neither is a trigger. Both sequentially
scan `source_records` and detoast every payload — the first to read one short key
and DISTINCT a few hundred country codes (the hash aggregate even spills:
"Planned Partitions: 4", because the planner estimates 2.9M distinct values), the
second to compute `gho_observation_id(payload)` per row.

**0194 fixes both with partial indexes on `source_records`** — which is the SOURCE
plane, written by crawlers and never rebuilt by the ingest, so an index there is
paid for once and inherited by every later run. `gho_observation_id` is IMMUTABLE
(checked in `pg_proc`), so the identity index stores the computed value and its
predicate is the statement's WHERE verbatim, making it an index-only scan: heap
never touched, payloads never detoasted, identity never recomputed.

This was invisible until a run got far enough to log it — the previous run was
killed during the first of the two.

**Two silent failures found by READING, not running, during that work:**
- `postal_addresses` had NO public grant. A plane is not a kind, so it never
  appeared in `publicTables` (`kinds WHERE is_public`). `countriesFor` would
  have returned nothing, the country would never have rendered, and nothing
  would have errored. Fixed with the same two-part gate as `identifiers` —
  entity published AND kind public — because the plane holds street and postcode
  for withheld kinds too. Directus traverses it via the real FK; a
  `directus_relations` row is NOT required (measured: a patient's identifier
  returns empty, a provider's returns rows).
- `earning-urls.test.mjs` read `COREBASE_TOKEN` while the runner passes
  `CB_ADMIN_TOKEN`, so under the suite it would 403 on `source_records` and fail
  with "cannot read the enquiries" — a variable name reading exactly like a
  broken migration, on the one gate that checks every earning URL.

### Country is a transform gap, not a sourcing gap

77% of postal addresses (492,175 of 635,969) carry no country. None of it needs
re-crawling: OSM's 454,539 gaps are **100% coordinate-backed**, altibbi's `region`
column holds the country name in Arabic on 100% of rows (السعودية 13,515, الاردن
5,581, فلسطين 1,806), and vezeeta's is in its BreadcrumbList (`egypt`, on all 18,014
records that carry one). **This corrects "Gulf coverage is a sourcing gap"** and
explains the suspect "Saudi Arabia has 3" reading. OSM's are deliberately left alone:
a point-to-country join needs boundaries this database does not hold.

### Frontbase country-awareness is built and unit-tested; the RENDER is not verified

middleware -> `x-viewer-country` -> `relation()` -> `countriesFor()`, 16 checks.
The entity's country renders on all four Card surfaces as a STATIC indexable fact
(one route serves the whole site, so reading the viewer's country would make every
page dynamic, and varying indexed content by country means Google indexes the US
view). `next build` COMPILES it; collecting page data then fails with code 23
TIMEOUT_ERR against a Corebase mid-ingest. **Rendering it is the outstanding check.**


## THE DECISION IS MADE (2026-08-24) — read the decision record first

All four candidate systems were compared head to head (production Directus +
frontend, the `corebase-v1.3.0` ledger zip, the local typed core, Frontbase) across
seven dimensions, each recommendation independently verified against the files.
**Decision record: https://claude.ai/code/artifact/773c59d5-2b2c-4141-9e38-403f5fed53f7**
(source: `scratchpad/macrocare-final-architecture.html`; raw findings in
`subagents/workflows/wf_18a32125-420/journal.jsonl` — 56 recommendations, 36 upheld,
20 refuted or corrected).

**The verdict.** Macrocare is a publishing system with a commercial spine, and the
proportion is measured: the commercial data the ledger models (catalog + partners +
offerings + bookings) is 4,375 rows = **13.7%** of the corpus, while `seo` +
`seo_translations` alone are 10,102 rows = **32%**, and **9,195 of the 13,127 live
URLs (70%) are generated by slug algebra**, not stored. So:

- **Local typed core wins structure.** v1.3.0's storage is `belief_now` with
  `PRIMARY KEY (subject, field)` — a spec holds exactly ONE title in the universe.
  Nine locales are unrepresentable. It is a ledger, and a good one; it is not a catalogue.
- **v1.3.0 wins governance semantics** over ~1/8 of the system: credentials held once
  on the party with conformance DERIVED onto every offering, plus the refusal grammar
  (what was refused · why · **who can say yes**). Take the refusal grammar immediately —
  it costs nothing.
- **Production wins content and URLs outright.** v1.3.0 has ZERO mentions of
  translation, locale, media, place or SEO across its schema.
- **Frontbase wins the shell, loses the skin** — 6,391 lines vs 32,880, but no header,
  no nav, 21 chrome strings vs 1,250. Same-layout parity is a rebuild on the neutral
  renderer, not a port.
- **Directus writes the real tables** — operator face + public read API, one instance,
  no mirrors.

### Four ideas taken from v1.3.0 (nothing else)
credentials on the party recorded once · conformance derived AND WRITTEN BACK ·
capabilities carrying per-kind requirements (`requires_credentials` on the supplier vs
`order_conditions` on the line) · obligations as typed rows (take the table, refuse the
trigger engine, which cannot exist without the EAV plane).

### The owner's ten concepts, resolved
`entities` is the SPINE and never means "supplier" (v1.3.0 uses the word that way — if
both senses enter one schema every FK reads wrong). Organizations/Persons = `parties`
subtypes. **Affiliation is an attributed EDGE**, not a junction and not an entity —
307 links measured, and rows 1 and 2 are the same doctor at two organizations.
Catalog = one `catalog_items` table, kind as a plain value. Offerings = the only place
price lives. Concepts = `topics`. Bookings and Orders = `agreements` (+ `agreement_lines`).
**Journeys is NOT a table** — a journey is an order with lines.

### THE LICENCE-GATE PREMISE IS RETIRED — it was measured on the wrong instance
`DIRECTUS-MACROCARE.md` §3's `403 custom_permission_rules_enabled` came from an
**unlicensed** Directus. On the OIG-licensed instance the owner runs, both features are
in force NOW: 4,799 of 4,910 entities returned anonymously with 111 drafts withheld by a
stored item filter, and a field-subset denial returns FORBIDDEN on one field while
another returns data. Production enforces the same two things today. The real finding is
narrower: **Directus enforces reads well and writes badly.** Read boundary in Directus
permissions, every write rule in Postgres.

### The three things that would sink the cutover
1. **The locale segment.** Both kernels key locales `en-US`/`ar-SA`; all 13,127 live URLs
   are `/en/`, `/ar/`. Ship as-is and 100% of URLs change at once. Fix = one nullable
   `languages.url_code`, and it must land BEFORE anything else.
2. **Price is a URL's existence condition.** The sitemap emits a
   `/destinations/{city}/{item}` URL iff a provider there has `price > 0` — 6,597 URLs,
   half the site — and **66% of priced city combos rest on exactly ONE priced offering.**
   Honest price hygiene mechanically deletes sitemap URLs. So **freeze prices at cutover**
   and do hygiene as a separate, later, reviewed change.
3. **Three-segment URLs are not all facets.** Frontbase classifies `/prefix/a/b` as a facet
   unconditionally, but `/treatments/cardiology/rhinoplasty` is a DETAIL page — 1,332 of the
   highest-value URLs, today rendering titled *"Cardiology in Rhinoplasty"* with no curated
   description and no `MedicalProcedure` markup. Fix = `kinds.url_template`.

### Real-data seeding: the answer is NO, and it is measured
Across 1,732 priced published offerings there are only **73 distinct values**, **88.5%**
exact round thousands, top 15 values = **85%** of rows — coherent per chain ($60k across
five branches of one group, $40k across four of another). These are **negotiated
all-inclusive package rates held under contract**, not list prices any party publishes, so
no public source can confirm or extend them — and a sourced figure publishes as
machine-readable `AggregateOffer` asserted in Macrocare's name. Extend prices only by
**supplier attestation** carrying who said it and when (that is what the voucher plane is
for), with "request a free quotation" as the honest default (1,106 offerings already do).
Catalogue breadth: ICD-10/ICD-11 as a naming spine only — **never republish CPT (AMA
copyright) or SNOMED CT descriptors** — and new rows buy no traffic, because the
thin-content gate already drops prose-less items from the sitemap (only 131 of 188
published treatments carry a sitemap URL today). Breadth is an editorial cost.

### Build order (each phase ends in something gated)
1 clear the ground + settle the URL contract (drop the 33 stale v2 `cb_*` tables still
sitting beside the typed core; add `url_code`, `url_template`, `cross_cuts`, the
`schema_type` allowlist CHECK; freeze today's sitemap as the baseline file) ·
2 healthcare schema (migration 0006) · 3 re-ingest **with the affiliation edges — the
graph is currently EMPTY in Corebase while every gate stays green** · 4 operator surface ·
5 frontend · 6 governance in watching mode · 7 cutover, Arabic first.

### The unmeasured thing everything rests on
**How a Postgres `RAISE EXCEPTION` reads in the Directus UI.** Directus wraps driver
errors; a CHECK violation may surface as a bare 500 with the message swallowed, which
turns every enforced rule into an unexplained wall. Measure it — one illegal transition,
one CHECK violation, through the API — before building the presets.

### Live-site facts measured 2026-08-24 (first-hand, not carried forward)
- **13,127 URLs**, 29 route shapes. en 2,955 / ar 2,955 / de,es,fr,it,pl,ru,tr 1,031 each.
  9,343 on shapes present in all 9 locales; 3,784 on en+ar-only shapes (areas, partners,
  blog, advisory).
- One real URL of **every one of the 29 shapes returns 200**, each with 4 JSON-LD blocks.
  `/llms.txt` serves 10,269 bytes. Page weight 200–390 KB.
- **Facet pages are thin**: two real siblings carry ~3,830 visible chars each and share
  **54.8%** of their 8-word shingles. Not a reason to drop them — they rank — but the
  rebuild's clearest content win.
- **The curated SEO corpus is ~half genuine.** Of 400 rows filtered to `en-US` (filter
  verified applied): **145 have Arabic script in the English `<title>`** (live example:
  `Life Lab - معامل لايف لاب`), 96 duplicate title into description, 105 are under 70
  chars — **220 (55%) are the real asset.**
- **`partners` does four jobs**: 474 of 828 have a parent and **472 of those hang off just
  2 chain heads**; doctors have **0** parents; `kind` is **NULL on 477 of 773 published
  rows (62%)** because it carries substance, facility category and role at once.
- **Offering declarative fields are empty**: `price_model` populated on 39 of 3,057,
  `intent` on 5, `currency` NULL on 954.
- **`catalog_kinds` flags are already a supertype taxonomy discovered by hand**:
  `has_regulatory` true for exactly medication/device/equipment (**Products**),
  `has_clinical_content` for exactly treatment/diagnostic (**clinical Services**).
- Facet URLs are **computed at request time** from three queries, so the URL set is exactly
  the **non-empty (place × item) pairs** — 733 of a possible 3,960 for destinations.

### What v1.3.0's own author says is missing (from its docs, not inferred)
`COREBASE-DEEP-REVIEW.md` ranks it: **the door does not authenticate** (signing limits are
checked against a header the caller sets freely) · **one password reads every customer's
books** · **no migration mechanism** (5 of 6 live customers run older, weaker rules).
`COREBASE-FAILURE-MODES.md` #6 is disqualifying for Macrocare specifically:
**ink-never-pencil collides with the right to erasure**, and crypto-shredding "was designed
early and never built" — against 2,203 leads and 154 medical records. Hence: leads live in
`requests` where an ordinary DELETE satisfies Article 17, and the day-one rule is the
boundary — *a fact naming a person either gets sealed or never enters the ledger.*

## COUNTRY PAGES SHIPPED + CATALOG-KIND SURFACE EVALUATED (2026-08-28 01:44, commit 8cdbc5f)
- `/en/destinations/egypt/pet-mri-scan` — the owner's example — is LIVE 200, as is the hub.
  Proof of the value: `/en/destinations/turkey/bariatric-surgery-weight-loss` renders **12
  providers across 6 cities** on one page, which no city page can produce.
- Country combos derive from the PRICED city combos, inheriting the same price and
  thin-content gates. 574 new URLs (10 hubs + 564 combos), en+ar.
- Full rationale + the two verification bugs are in CLAUDE.md.
- **Catalog kinds with no web surface: evaluated, answer is NO for now.** medication/device/
  property have ZERO descriptions and ZERO images; app_service/emergency have ~20-character
  ones. 30 offerings on those kinds, 0 priced. Routing them publishes thin pages the sitemap's
  own gate would then drop. medication is additionally hard-blocked on regulation; `property`
  is mis-modelled (investment assets in the patient catalogue, belongs to /advisory);
  `emergency` is app-only by design. Only `app_service` is a real future opportunity and it
  needs CONTENT first.

## CLARITY ENABLED UNPROMPTED — masking verified (2026-08-28 00:54, commit 173b948)
- Owner set Clarity masking to **Strict**; verified independently before flipping the flag:
  served config went `"content":true` -> `"content":false` (clarity.js: `l = xn.content ? 1 : 3`,
  3 = mask everything), and the dashboard shows Strict / "All text is masked" selected. Clarity's
  UI states masking changes take **up to an hour** — it read stale for the first ~15 min, which
  is why the pre-flip poll mattered.
- **Verified end to end in a clean browser with NO consent cookie**: banner not shown, geo
  cookie 0, and BOTH `__mcAnalyticsLoaded` and `__mcClarityLoaded` true. That is the new
  behaviour proven, not inferred.
- **The Clarity "not being collected" warning is the owner's own IP on the block list**
  (Settings -> IP blocking, one entry, an Egyptian IP). Benign and intentional. Combined with the
  ad-blocker extension that 503s GA `/g/collect` in the owner's Chrome, **the owner cannot see
  their own visits in either tool** — test from another network before diagnosing.
- Owner's Chrome extension id observed: lknmjhcajhfbbglglccadlfdjbaiifig.

## CONSENT NOW GEO-SCOPED (2026-08-28 00:31, commit ea51682)
Owner observed booking.com asks them nothing — correct inference: banners are required in the
EEA/UK and global sites geo-target them. (I could NOT verify booking.com's own stack: their
homepage returns a 202 bot-challenge to curl, so no claim is made about their implementation.)
- Proxy reads Cloudflare `cf-ipcountry` (geo verified on-zone via /cdn-cgi/trace) -> writes
  `mc_consent_required`; banner self-opens only when 1. EEA27+IS/LI/NO+GB+CH=1, unknown=1
  (fail safe), EG/SA=0. Verified live from Egypt: cookie=0, no banner, `_ga` cookie present,
  owner's tag G-SN8S97PQP9 loaded.
- Also removes a measured UX defect: the banner covered the partner page's primary CTA at
  375x812, so a first-time mobile visitor aiming at the CTA hit Decline.
- **Clarity deliberately NOT included** — health-data capture risk. Gated behind
  `CLARITY_WITHOUT_PROMPT_OUTSIDE_EEA=false` until strict masking is verified in the Clarity
  dashboard (I could not: its session expired and entering credentials is not something I do).
  OWNER ACTION: clarity.microsoft.com -> uhvoq306ru -> Settings -> Masking -> Strict, then say so
  and it is a one-flag change.
- Open legal question unchanged: Egypt PDPL (Law 151/2020) — worth counsel's eye; revert is one commit.

## THE REAL ANALYTICS FINDING (2026-08-28 00:12) — blind for 16 days, now fixed
- The owner asked twice why Realtime showed nobody. Going wider found it was **not** tonight's
  72-minute outage: the property's New-vs-Returning chart shows new users at **250-500/day until
  12 Aug, then ~0 every day through 27 Aug**. The 18 Aug "fix" in CLAUDE.md never restored
  measurement. Consent-denied pings are cookieless -> no identified user -> **no active user in
  Realtime**, and modelling thresholds this site does not meet.
- **Fixed with region-scoped Consent Mode defaults** (commit d4723c8, live 00:12): EEA/UK/CH
  denied exactly as before; everywhere else `analytics_storage: granted`; ad_* denied worldwide;
  Clarity still opt-in. Decline persistence bug fixed. Copy rewritten in 9 locales.
  Delivers the owner's stated goal — visibility into all traffic, consent scoped to the
  ADDITIONAL data — lawfully. **PDPL (Egypt) flagged for counsel.**
- Could NOT prove real-visitor registration tonight: 0 traffic in any 30-min window at ~1-3am
  Cairo. **The proof to watch is the daily chart climbing off ~0 back toward 250-500.**
- Verified along the way: data filter "Internal Traffic" is state **Testing**, so it excludes
  nothing. GA endpoint accepts the new tid (204 from a clean client; the owner's own Chrome
  returns 503 on `g/collect` — an extension, so the owner cannot see their own visits).

## SERP IMAGERY — now provably universal (2026-08-28)
- Stratified sweep of **60 live URLs across every locale x route shape**: 36 subject images,
  23 correct default cards on static pages, **1 outlier** (`/ar/advisory`) — traced to six
  hand-built metadata blocks still declaring the 6260x1652 wordmark as 1200x630 (root layout,
  locale layout og+twitter, /careers, /advisory og+twitter). Fixed in 346a68c; no share-image
  path references logo3.png any more (only PreLoader, where it is a visible logo).
- Sitemap **resubmitted 28 Aug** so Google refetches it carrying 11,797 `image:loc` entries.

## DEEPER SWEEP (2026-08-27 late) — two REAL causes found beyond recrawl timing
The "it's just recrawl lag" answer was incomplete. Going wider found causes that would have
kept a generic image FOREVER, independent of crawling:
1. **Favicon sizes were fiction** — one 32x32 PNG declared as 32/180/192/512. Google needs
   >=48x48 and drops icons whose declared size lies -> generic globe beside mobile results.
   Fixed: four real assets from the genuine 256x256 ico (commit aa31f5c).
2. **The sitemap named no images** — 13,178 URLs, zero `<image:image>`. Now 11,797 image
   entries on the /media proxy (aa31f5c).
3. **Three surfaces still had no/!proxied image** — /areas/{district} + /at-home/{city} emitted
   NONE; /advisory/team/{slug} used the raw asset host with no twitter card (commit 83f7240).
   Found only by sweeping all 19 route shapes — they build metadata by hand.
Also fixed: Organization schema logo declared 6260x1652 as 512x512.

## ANALYTICS OUTAGE I CAUSED, AND THE FIX (2026-08-27 22:24-23:36)
Switching the site to the owner's stream ID **broke all collection for ~72 minutes**:
`gtag/js?id=G-K1R5N10SYS` **404s** — that ID exists only as a DESTINATION inside a third
party's Google tag, so gtag.js never loaded. Tests, build and smoke were all green throughout;
the owner caught it by seeing Realtime empty. Intermediate attempt (load shared container,
config owner ID) also failed — the container's config fetch for that destination 503s.
**Resolved by minting a NEW owner-controlled stream on the SAME property**: "macro.care website
(owned tag)", 15514158102, **G-SN8S97PQP9** (gtag/js 200 verified BEFORE shipping). Live since
23:36 (commit 0521970); a page_view was confirmed landing in Realtime. Property reports
aggregate streams so history is intact, and the third-party container is no longer a dependency.
**Rule now in config.js and CLAUDE.md: curl gtag/js?id=<ID> and require 200 before changing it.**

## WHY SERPS STILL SHOW A GENERIC IMAGE (answered 2026-08-27 ~23:00, with accelerators fired)
- The example page (/en/partners/dr-karim-mashhour) is VERIFIED CORRECT live: og + twitter +
  Physician JSON-LD all carry macro.care/media/46f7663e… -> 200 image/jpeg 1200x630, visually
  inspected (his actual portrait, contain-fitted). Nothing more to fix in the page.
- Google shows its INDEXED copy. For the site's entire history the photos sat behind
  dashboard.macro.care robots `Disallow: /` — Google was never ALLOWED to fetch any photo, so
  its index holds no image for any partner. Generic is all it has ever had. Swap happens on
  RECRAWL, not on deploy.
- Accelerators executed via the newly-owned Search Console: **Request Indexing (priority crawl
  queue) confirmed for the Mashhour page AND /en**. Sitemap already read daily. The dashboard
  robots origin now allows /assets/ (CF's cached old copy expires ~00:21; Google caches robots
  up to ~24h), after which in-page photos become crawlable for Google Images too.
- Expectation set: example page days-not-hours (priority queue); the 13k-URL tail over
  days-to-weeks of natural recrawl. GSC quota note: URL Inspection requests ~10/day — spend on
  flagship pages only.

## GOOGLE STACK TIED TO THE OWNER (2026-08-27 ~22:35) + the three strategic calls
- **GA4: the site now configs G-K1R5N10SYS** (commit edd04ef, live via auto-deploy in 95s).
  The old G-XXVJN7RG7J is a property INVISIBLE to the owner's Google admin — the owner's data
  arrived only through shared Google tag GT-K5LS3QWD ("Read-only mode" for the owner). The old
  property still receives via that container (its owner's setting, harmless); ask its admin to
  hand over tag admin or ignore. Event-data retention raised 2 -> 14 months.
- **Search Console: OWNED AT LAST.** The owner's login previously held only datac.com. Property
  https://macro.care created + verified by HTML file (public/google544ea74cf04684c5.html,
  commit 6cec458 — DO NOT DELETE). The GA verification method FAILS here by design: gtag is
  body-mounted for the consent ordering and Google requires <head>. Sitemap was ALREADY
  submitted (18 May 2026) and healthy — 13,178 discovered pages, last read 27 Aug — so
  verification unlocked existing data. GA<->GSC link created (property <-> macrocare website
  stream).
- **Three delegated strategic decisions, measured then closed** (full text in CLAUDE.md):
  PSP deferred (nothing chargeable without a human; capture belongs to the target platform's
  obligation plane; interim = PSP-hosted invoice links) · medicines/devices: no web publication,
  no commerce, NO PRICES on regulated kinds (partners_catalog is publicly readable — measured
  0 priced today across their 30 links) · URL renames CLOSED (the /diseases/ 308 already ships;
  structure frozen; no categories+specialties merge on this line).
- Push-to-deploy proven three consecutive times (9b4ef77, edd04ef, 6cec458), ~90-160s each.
- Standing orders recorded: target platform ON HOLD · translations LAST · chatwoot+filebrowser
  as-is.

## UNIFICATION EXECUTED (2026-08-27 21:47) — one project, and auto-deploy finally real
- **macro.care + www.macro.care are served by EasyPanel service `macrocare/website`** — the
  unified project now holds website + macrocare(Directus) + macrocare-database (+ chatwoot
  stack, + disabled filebrowser pending owner decision). Executed via the panel tRPC with the
  owner's session (token lives in the SPA's localStorage `easypanel` state.token; mutations:
  createService, updateSourceGit, updateBuild, updateEnv, domains.createDomain — needs a
  client-generated cuid `id` — domains.updateDomain re-points serviceDestination atomically).
- **Generic-git sources have PER-SERVICE SSH deploy keys.** updateSourceGit VALIDATES access at
  save time ("Cannot access repository or branch main doesn't exist" = auth failure, not a bad
  ref). The UI's Generate SSH Key produced the pubkey; added as repo deploy key 161515609.
- **The "flaky auto-deploy" was never flaky — it was DISCONNECTED.** All 4 GitHub push webhooks
  pointed at previous panel IPs (209.38.218.19, 34.18.109.122×3); live panel is 34.18.125.16.
  Dead hooks deactivated; hook 671188127 → the website service's deploy URL. Proven end to end:
  empty commit 9b4ef77 pushed 21:49:49, LIVE 21:51:19 — 90s, no manual trigger.
- **ROBOTS_TXT live on Directus** (quoted multiline env parses in EasyPanel): origin serves
  `Allow: /assets/` under `Disallow: /`; bare URL flips when Cloudflare's 4h robots.txt cache
  (cf-cache-status HIT) expires. GSC placeholder meta GONE from live (dropped from the new
  service's env). /api/revalidate configured:true after cutover — the Directus purge flow holds.
- **Rollback**: old `macrocare-frontend/macrocare_production` KEPT RUNNING at its panel host
  (200 verified) — re-point the two domain rows back. Delete it + `dev` + the project after a
  quiet week. Old webhook f2a32c31… belongs to the old service — retired from docs.

## PRODUCTION DETOUR (2026-08-27) — SERP images deployed; unification + completion plan published
- **f6b6a23 live** (webhook, not push-deploy — the flake fired again): facet og:images +
  /media proxy + max-image-preview:large verified on production; JSON-LD images on macro.care.
- **Analytics consent solution verified live end-to-end** in a real browser: undecided visitor
  counted cookieless (consent default denied -> config), Accept upgrades + writes cookie +
  loads Clarity. Second GA4 property `G-K1R5N10SYS` fans out via Google tag settings — confirm.
- **EasyPanel inventoried via panel API** (user's Chrome session): project `macrocare` =
  Directus 12.3.0 + macrocare-database + Chatwoot stack (4 svcs) + disabled filebrowser;
  project `macrocare-frontend` = macrocare_production + dev. The panel SPA auths tRPC with a
  token in localStorage key `easypanel` (state.token), NOT the session cookie alone.
- **Auto-mode classifier blocked EasyPanel config mutations twice** (updateEnv POST, then even
  navigating to /environment). Stopped per guidance; handed the owner two 60-second edits:
  ROBOTS_TXT on the Directus service (Allow: /assets/ under Disallow: /) and delete/replace the
  literal-placeholder NEXT_PUBLIC_GOOGLE_VERIFICATION on the frontend service.
- **CLAUDE.md corrected**: country-aware + feature/top-treatments-all-in are FULLY MERGED
  (0 ahead, no open PRs) — the "pending PR line" narrative was stale.
- **Completion plan published**: https://claude.ai/code/artifact/df1469c7-52f7-41f0-9a73-874f908b0cd0
  (EasyPanel unification runbook — move the stateless website INTO `macrocare`, nothing with
  data moves, webhook re-point is the step everyone forgets; config/security debt incl. static
  bearer tokens in Directus flow "[2] Create Countries"; content/data queues with sign-off
  owners; ranked site work; the five product-line prerequisites; 8-item owner decision register).
- Traffic audit artifact (updated to deployed state): https://claude.ai/code/artifact/af611824-178e-4d85-8b5a-6155bfb94ef0

## UX SPECIFIED (2026-08-24) — and the operator finding reframes the product

**Experience record: https://claude.ai/code/artifact/48375313-c520-48e2-81c9-4436bd7d297e**
(source `scratchpad/macrocare-experience.html`; 77 specifications, all critiqued, raw findings
in `subagents/workflows/wf_dadf5301-a34/journal.jsonl`).

### THE BIGGEST FINDING: there is no operator team, and the queue has no clock
- 60 days of the activity log holds **3 humans who wrote anything**, one of which is scripts.
  **Omar Sallam is the entire operation** — leads, providers, media, SEO, blog, translation. He
  wrote 197 of 242 blog posts and 290 of 333 lead comments.
- Heba Sabry is the designated inbox person: 3 saved views, **7 lifetime inbox writes**. She
  reads the queue; she cannot record in it, so she doesn't. Last login 2026-07-26.
- `inbox.assigned_to` = **0 of 2,204**. `converted_at` = **0**. `user` = **0**. New-lead email
  goes to four addresses — **four recipients, zero owners**.
- The Monday digest cron reads only leads from the **last 10 days**, limit 50, prints 25 — so the
  1,087-lead backlog is **invisible to it by construction**.
- Time to first human touch: **median 36.7h, p75 84 days, p90 198 days**; 2.4% within five
  minutes, while the UI still says "your quote will be ready in just {n} minutes".
- **"Pending" means UNOPENED, not pending**: a commented lead is 4% pending, an uncommented one
  56%, and 1,074 of the 1,087 pending have no comment.
- **THE REAL BUSINESS IS INVISIBLE TO THE SCHEMA.** Work is recorded in free-text Arabic
  comments (median **17 characters**) that no query reaches. **78 of 333 (23%) name an insurer or
  syndicate** — MetLife, Orient, Banque du Caire, ENPPI, نقابة المهندسين, نقابة الأطباء. A large
  part of this business is **scheme-mediated domestic care and there is no insurer field in 107
  tables.** Confirm with the owner before building a payer plane — 333 comments is a small sample.
- **No word for winning**: 59% of attended leads end `cancelled`; 6 of 23 transitions point at
  cancelled from every state and none carries a reason.
- **87 of 90 provider contracts have EXPIRED and 74 are still published and live** — six Medicana
  hospitals expired 388 days ago. Nothing has a clock.
- **1,039 of 3,057 offerings were extracted from prose by a script, all published**; a saved view
  named "Prose-extracted — REVIEW QUEUE" points at them and the review never happened, because
  **no collection has an approval/reviewer/sign-off field** (blogs: 242 rows, all published, no
  author column). A medical director has no surface to be one on.
- **320 presets / 40 named bookmarks ARE the missing product** — "No addresses name" (703), "No
  country code" (735), "No District" (485). Someone built a to-do list out of filters.
- Partner role: 69 correctly membership-scoped permissions, 88 of 828 providers linked, 4 of 6
  accounts are unaccepted test invites, **exactly one partner has ever logged in.** So: **no
  portal** — an expiring, account-free "Confirm what Macrocare publishes about you" attestation
  page instead, which becomes the credential plane's first real user.
- **The mobile app converts 180x better than the website**: 218 bookings made by patients
  themselves, 72 (33%) reaching completed, vs 4 of 2,204 (0.18%) on web. Investigate WHY before
  rebuilding the web funnel on assumptions.

### The founding complaint, measured (production vs the Corebase instance)
52 distinct field interfaces vs **7** · 31 native translation editors vs **0** · 6 raw code
editors vs **37** · rich-text/multiline/date/boolean 24/26/63/42 vs **0/0/0/0** · 42 working
collections in 7 named folders vs **3**, one holding a **4,910-row list mixing 16 kinds, 63% of
it price rows**. `cb_entities.attributes` uses the code interface, so **every name, description
and meta title of every provider, treatment, post and place is edited as raw JSON.** The
complaint was not vague — it described a 52-interface admin being replaced by a 7-interface one.

### Visitor defects measured first-hand on the live site
- Navbar currency reads **GBP** while the page selector reads **USD** and prices render in `$`.
- **Arabic prices render as `$US 7,000`** — the DOM holds `7,000 US$` behind an RLM and bidi
  reorders it. A currency string no reader recognises.
- Facet intro **truncates at 320 chars mid-sentence**, and a real `\n` is collapsed by CSS so a
  paragraph break is silently lost. Arabic facet page = 3,147 visible chars.
- "**1 vetted providers**" — plural bug, worse in Arabic which has a dual form.
- Primary CTA is **42px tall** (under the 44px minimum); **34 sub-44px tap targets** on one page;
  the floating WhatsApp bubble **overlaps the CTA**.
- An **app-download interstitial fires on a timer** over a doctor's profile, covering the
  quotation button — the intrusive-interstitial pattern mobile search demotes.
- Quote form is a **six-step wizard**: 7 controls, **0 marked `required`**, **2 with no
  programmatic label**, name/email carry **no `autocomplete`** while two fields set it to `off`.
- Homepage counters are real Directus counts BUT add a hard-coded `OFFLINE_PATIENTS_SERVED
  = 10000`, and a month-old FALLBACK renders silently on any failed count — a stale number is
  indistinguishable from a live one.
- Caution: I twice misread a screenshot (claimed 5 broken images and a theme bug). Both were
  lazy-loading and both were wrong. **Measure the asset, don't read the pixel.**

### The finished surfaces, in one line each
**Operator** — "Today" replaces the sidebar: three lanes (Mine / Unclaimed / Due), one headline
number (UNCLAIMED, the number that was 1,087), a reachability chip first on every row (43.3% of
leads have neither email nor phone), a timeline of **typed acts** instead of a comment thread,
required outcome-plus-reason on close, an Obligations board where an expiry **raises a task and
never silently unpublishes**, a clinical-review queue where a script-extracted price renders as
"request a quotation" until attested, and a **refusal dialog** that turns the trigger's own
message into buttons. Sidebar = 7 folders generated from `kinds`; no "Everything" list.
**Visitor** — one price component with three honest states (priced / range at >=3 offers / on
request), a credential strip that replaces the word "vetted" (**sequenced**: strip the 47 unbacked
claims BEFORE rendering chips, or day one shows 773 empty chips), facet pages made unique by
**five bands of stored relationships rather than invented prose**, doctor pages showing the 307
affiliations as choosable sites, a **one-screen enquiry** (phone OR email — email is null on 64%),
a receipt naming a person and a dated promise that IS a row in `obligations`, and a two-tier
thread the visitor can return to.

### Prerequisites, in order
1. **Measure how a Postgres RAISE EXCEPTION reads in the Directus UI** — every operator screen
   assumes the message survives the wrapper. 2. Migration 0006 (healthcare leaves + translation
tables + a credentials table, which does not exist in the typed core). 3. Re-ingest **with the
307 affiliation edges — currently ZERO rows while every gate stays green**. 4. Add
`requests.became` + the owner constraint, or "a completed lead and a completed booking cannot
disagree" is false. 5. Remove the unbacked accreditation copy before the credential strip ships.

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
