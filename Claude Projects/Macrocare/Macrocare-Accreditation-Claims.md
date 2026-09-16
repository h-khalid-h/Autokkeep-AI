# Macrocare — accreditation & credential claims inventory

Complete sweep of the frontend (locales × 9, components, llms.txt, schema.org
builders), produced 2026-08 for Phase C. **47 distinct claims**; the backend now
has the `accreditations` + `accreditation_bodies` collections (evidence-gated)
to back or retire each one.

**The rule:** a badge or claim renders only from an accreditations row with an
evidence file and an unexpired `valid_to`. Two-step ship: backfill every claim
that has evidence FIRST, remove the residue second — never 16→0 in one deploy.

**Already executed:** the 9 dead strings (zero render sites) are deleted from
all 9 locales (`adfeeee`), including two "Certified Medical Review Board"
strings the in-repo disclaimer explicitly forbids. The Arabic divergence
(H1 — AR claimed "certified surgeons" where EN never did) is fixed.

## Owner decisions required — live claims, by exposure

### Named-accreditor (JCI/ISO) — 6 live
| # | claim | where |
|---|---|---|
| A1 | "All procedures from JCI-accredited hospitals" | **global navbar, every page, 9 locales** — the single highest-volume falsifiable claim |
| A2 | "Find world-class, JCI-accredited hospitals…" | homepage hero |
| A3 | "JCI & ISO Vetted Only" | homepage trust section |
| A4 | "We evaluate hospitals based on international accreditation (JCI, ISO)…" | /partners FAQ **+ FAQPage microdata** (machine-ingested) |
| B9 | "over 4,500 certified healthcare providers" | /faq **+ FAQPage JSON-LD** — also numerically unsupported (297 partners) |
| H2 | AR omits "(JCI, ISO)" where 7 other locales assert it | partnersFAQ1A |

### Ranking claim
| D1 | **"Top 3% Doctors"** — the `<h1>` of /app in all 9 locales; no methodology, no authority, no dataset. Classic unsubstantiated-comparative fact pattern. |

### Sitewide machine-readable
- E4/E5: "certified healthcare providers" in the schema.org Organization
  description (every page) and the meta-description fallback
- E7: "internationally accredited hospitals" composed into **244 destination SEO
  rows × 9 locales** in Directus by scripts/seo-compose-destinations.py — lives
  outside the repo; needs a data pass, not a code change
- E8: `isAcceptingNewPatients: true` asserted per-provider with no data (the
  file's own comment admits it)

### "Verified by Macrocare" class (~50 keys, ~9,100 pages)
F1 shield badge on every partner card; F2 navbar "All destinations feature
verified clinic partners"; F9 the verified/vetted phrasing across entity FAQ +
AI-summary blocks. These assert Macrocare-as-certifier. Defensible only once the
verification process is documented; otherwise soften to "network partners".

### Generic "accredited/certified" copy — 9 live homepage strings (B1–B8, C1–C4)

## Recommended sequence
1. Owner + coordinator attempt evidence backfill: for each partner claimed
   accredited, obtain the certificate → `accreditations` row (body, identifier,
   valid_to, evidence file) → publish. Bodies seeded: JCI, ISO, GAHAR, CBAHI,
   MOH-EG, TEMOS.
2. Wire the frontend badge to the accreditations row (render rule above); the
   "Verified by Macrocare" badge becomes conditional on a documented check.
3. Then rewrite the residue: A1→"from vetted partner hospitals" (or per-evidence
   "including N JCI-accredited hospitals"), D1 removed or sourced, B9 count from
   networkMetrics, E7 recomposed without "accredited", E8 dropped.
4. The full claim-by-claim table with file:line locations is in the session
   transcript inventory (agent sweep, 47 rows) — ask and it will be expanded here.
