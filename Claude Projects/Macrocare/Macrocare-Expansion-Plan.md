# Macrocare Expansion Execution Plan
*Source: live Directus data (published partners), analysed automatically. Base counts: 177 catalog treatments · 284 published partners · 1,716 priced coverage links across 5 destination countries.*

## How to read this
Each opportunity is tagged by who executes it:
- **🔧 SYSTEM** — I can do it in the CMS/codebase (some need your go‑ahead because they touch production).
- **🤝 BUSINESS** — real‑world partner recruitment / commercial work (yours); I provide the exact target brief.

The platform's real shape: a **Cairo‑centred surgical network** — deep in surgery, oncology, cardiology, ophthalmology, orthopedics, cosmetics; near‑empty in dental, diagnostics, wellness, alternative medicine, pediatrics, home‑services. Turkey is a strong but fragile #2 (breadth carried by ~4 hospitals). Expansion has three levers: **more destinations, more treatment categories, more partner types.**

---

## Opportunity 1 — Catalog data hygiene  🔧 SYSTEM *(needs your go‑ahead — production)*
13 catalog entries have zero supply **and** aren't bookable treatments. They dilute search, nav, SEO, and the "177 treatments" number, and are being machine‑translated for nothing.

**Clear test data (safe to delete):** `test catalog 1`, `test catalog 2`.
**Pseudo / app‑action items (product decision — archive or move out of `catalog`):** Chat, Call, Second Opinion, Medical Tourism, Macrocare Plus.
**"Emergency" pseudo‑treatments (not medical‑tourism bookable):** Heart attack, Intensive care, Burns, Intoxication, Accidents, General.

**Action I can take on your OK:** archive (reversible — set `status`) rather than hard‑delete, so nothing is lost. Say "archive the test + emergency items" and I'll do it and re‑verify counts.

**Also flagged by the translation pass (source‑content fixes, your OK):**
- `CBC` item — its English `description` says **"CBD description"** (wrong term).
- `Breast Cancer Surgery`, `Pancreatic Cancer Surgery` — a few numbered list headings lost their digits in the CMS export.

---

## Opportunity 2 — Recruit suppliers for 44 real, unsupplied treatments  🤝 BUSINESS
These are genuine treatments in your catalog with **zero partners** — demand with no supply. Ranked by category size (recruit one right partner → unlock the whole cluster):

| Priority | Category | Zero‑supply treatments to cover |
|---|---|---|
| **1** | **Dental (7)** | Root Canal, Wisdom‑Tooth Extraction, Full‑Mouth Rehabilitation, Periodontal Disease Treatment, Laser Teeth Whitening, Bone Grafting, Pediatric Dental Care |
| **2** | **Advanced diagnostics (4)** | Mammography, Genetic Testing, Blood Tests, Biopsy Analysis |
| **3** | **Wellness & preventive (8)** | Yoga Retreats, Meditation Therapy, Chiropractic Care, HBOT, Immune‑Boost Drip, Recovery IV Therapy, Antistress Drip, Skin‑Glow Drip |
| **4** | **Specialized pediatric (5)** | Autism Therapy, ADHD Treatment, Cleft Lip & Palate Repair, Pediatric Sleep Study, Pediatric Dental |
| **5** | **Home‑services (6)** | Vitamin Drip, Physiotherapy, Flu Vaccine, Radiology (home), Doctor Visit, Lab Testing |
| **6** | **Alternative medicine (5)** | Holistic Cancer Support, Cryotherapy, Cupping, Hydrotherapy, Nutritional Counseling |
| **7** | **Fertility (2) / Rehab (2) / Peds‑ortho (1) / Cosmetic (1)** | Surrogacy, Sperm Donation, Sensory Integration, Occupational Therapy, Pediatric Orthopedic Surgery, Laser Skin Resurfacing |

**Highest ROI:** Dental and Diagnostics — classic medical‑tourism magnets, and you have exactly **1 dental_center** and **0** mammography/genetic suppliers. One good dental clinic + one imaging/lab centre closes ~11 gaps.

---

## Opportunity 3 — Diversify partner types  🤝 BUSINESS
Current published mix is 90% doctors+hospitals; the "medical network" tail is far too thin for the catalog you advertise:

| Type | Now | Read |
|---|---|---|
| doctor | 192 | over‑indexed |
| hospital | 70 | strong |
| laboratory | 6 | thin vs diagnostics demand |
| radiology_center | 6 | thin |
| home_care_services | 3 | thin |
| pharmacy | 2 | thin |
| **dental_center** | **1** | critical gap |

Each lab / imaging / dental partner signed unlocks several zero‑supply treatments at once (ties to Opportunity 2).

---

## Opportunity 4 — Destinations: de‑risk Turkey, then broaden  🤝 BUSINESS
| Country | Partners | Treatments | Move |
|---|---|---|---|
| 🇪🇬 Egypt | 248 | 115 | broaden beyond Cairo/Giza (Alexandria 14, Luxor 2) — add wellness/rehab in Red Sea & Upper Egypt |
| 🇹🇷 Turkey | 22 | 87 | **de‑risk:** 87‑treatment breadth rests on ~4 hospitals → sign 5–10 more Istanbul/Ankara hospitals |
| 🇦🇪 UAE | 7 | 28 | thin — grow Dubai |
| 🇸🇦 Saudi | 5 | 31 | thin |
| 🇩🇪 Germany | 1 | 12 | token — premium‑tier opportunity |

**Concentration risk to fix first:** Turkey. It's your best non‑Egypt fulfilment path but a single‑hospital exit would gut it.

---

## Opportunity 5 — Origin vs destination clarity  🔧 SYSTEM
Your origin‑country personalization now serves **any** country (currency, framing) — good. Destinations are 5 countries, EG‑dominant. A visitor from an unmodeled origin (e.g. Kuwait) is correctly treated as an *origin* travelling **to** EG/TR — there's no false "Kuwait destination" promise in the data. Keep origin (many) and destination (5, growing) conceptually separate in copy; I can audit the messaging for any place that blurs them.

---

## Opportunity 6 — SEO/AEO leverage on real supply  🔧 SYSTEM
The programmatic treatment×destination SEO pages already exist. Expansion play: prioritise pages for the **87 multi‑country treatments** (real, deep supply) and the top destinations, and *avoid* generating pages for the 57 zero‑supply items (thin/empty pages hurt). I can align the sitemap/SEO generation to only the supplied treatment×destination pairs on your go‑ahead.

---

## Suggested sequence
1. **Now (SYSTEM, your OK):** archive the 13 non‑treatment catalog items + fix the 3 source‑content errors → cleaner catalog, honest counts, no wasted translation.
2. **Now (SYSTEM):** point SEO generation at supplied pairs only.
3. **Weeks 1–4 (BUSINESS):** sign 1 dental clinic + 1 diagnostics/imaging centre (closes ~11 gaps, highest ROI); sign 3–5 more Turkish hospitals (de‑risk #2 hub).
4. **Ongoing (BUSINESS):** wellness/home‑services partners in Egypt; grow UAE/Saudi/Germany.

*I can execute every 🔧 SYSTEM item as soon as you say go; the 🤝 BUSINESS items are ready‑to‑hand recruitment briefs.*
