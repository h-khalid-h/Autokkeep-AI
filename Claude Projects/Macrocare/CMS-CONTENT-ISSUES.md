# English SEO source — defects found during the translation wave

_2026-08-03. Surfaced as a by-product of translating `seo_translations` into 8 languages: to
translate a string you have to actually read it, and these did not survive that._

> **STATUS: the mechanical defects below are now FIXED in Directus.** 8 truncated strings
> repaired, 79 literal newlines removed, 8 stray-quote wrappings stripped — verified 0 remaining
> across all 8,827 rows. What is left needs an editorial decision and is listed under
> "Still open" at the bottom.

**All of these are live English `<title>` / `<meta description>` values in production.** The
translations were written from the *intended* meaning, so the localised versions are correct —
but the English originals still need fixing, and until they are, the English pages carry them.

## Truncated at the start — a leading character or two is missing

| Entity | Field | Live value |
|---|---|---|
| `cairo` (governorate) | description | "**plore** Cairo as a premier medical tourism destination…" — lost "Ex" |
| Hořovice (governorate) | title | "**iscover** medical tourism in Hořovice" — lost "D" |
| blog `aa848689` | title | "**Discove** healthcare…" — lost the final "r" |
| blog `b997fb9c` | title | "**mprehensive** kidney and urology care…" — lost "Co" |
| blog `cf982cfd` | title | "**pecialized** Pediatric Care at Macrocare" — lost "S" |

The pattern (always the first 1–2 characters) suggests an editing or import bug rather than
typing, so it is worth checking how these records were created.

## Truncated at the end

| Entity | Field | Issue |
|---|---|---|
| blog `c7790ab7` | description | Ends mid-clause: "…a comprehensive support system **that**" |

## Wrong or mixed language

| Entity | Issue |
|---|---|
| blog `d74723b4` | An Arabic title line is glued onto the front of the English description |
| blog `fb0616c6` | Trilingual pile-up in one field: Arabic, then English, then a duplicate Arabic block |
| blog `a3edf4ee` | Title and description are both Arabic in the `en-US` row, and the "description" is a comma-separated keyword list rather than a sentence |

## Content does not match the entity

| Entity | Issue |
|---|---|
| `pediatric-orthotics` (catalog) | The slug says **orthotics**; the title and description are entirely about **orthopedics** (children's bones, joints, muscles). One of the two is wrong. |
| blog `d372672a` | Slug is about CyberKnife at 57357 Hospital; the SEO title and description are generic Macrocare platform copy with no mention of either. |

## Formatting artefacts

| Entity | Issue |
|---|---|
| `scar-revision-surgery`, `rhinoplasty-nose-job` (catalog) | A **literal newline** inside the meta description, followed by a keyword-stuffed tail ("Scar revision, scar treatment." / "Rhinoplasty, nose surgery, nasal correction."). A newline inside a `<meta>` tag is not useful, and the tail is keyword stuffing. |
| `lip-filler-injections` (catalog) | Same keyword tail pattern |
| blog `b842f94b` | Description wrapped in stray curly quotes |
| blog `f20860ba` | Description wrapped in literal escaped double quotes |

## Description is just the title repeated, or near-empty

| Entity | Issue |
|---|---|
| blog `eff5595d` (home dialysis) | meta_description is the title repeated verbatim, 46 chars |
| blog `cf982cfd` | 75 chars |
| blog `dfcc4afb` (hand surgery) | description identical to the 65-char title |
| blog `b4982fb6` (kidney removal) | ~106 chars |
| `bone-grafting` (catalog) | 110 chars |

A description that merely repeats the title gives Google nothing to show and wastes the snippet.
These were translated faithfully rather than padded — inventing filler would have meant inventing
claims — so the translations are correspondingly short until the English is improved.

## Semantically wrong template

Several **procedure** pages describe themselves with condition language — "learn about the
symptoms, causes, diagnosis" — which does not apply: lip fillers, scar revision and corneal
transplant are procedures, not diseases. "Symptoms of a lip filler" is nonsense in any language.
The translations render these as *indications / reasons for the procedure*, but the English
should be reworded too.

---

## Why this matters beyond tidiness

These are the strings Google and the AI crawlers read. A description that stops mid-word, or
opens with "plore", is the snippet a prospective patient sees in the results page. Two of them
(`pediatric-orthotics`, blog `d372672a`) are worse than cosmetic — the page is describing
something other than what it is about.

Fixing them is CMS work, not code: edit the `en-US` row in `seo_translations` for each entity.
The translated rows do not need to change.


---

## Still open — these need a person, not a script

Everything above that could be repaired deterministically has been. These cannot:

| Item | Why it needs you |
|---|---|
| `pediatric-orthotics` — slug says orthotics, copy says orthopedics | Only you know which is correct; fixing the wrong one makes it worse |
| blog `d372672a` — CyberKnife/57357 slug, generic platform copy | The real copy has to be written |
| `dr-andre-horaczek` is a near-duplicate of `dr-joern` | Same doctor, two records — deduplicating is a content decision |
| Title `owned neurosurgeon` → repaired to "Renowned neurosurgeon" | Faithful repair, but a doctor page whose title omits the doctor's name is a wasted title. Worth rewriting to name him. |
| `guelcan-bulut` — "Prof." in title, "Assoc. Prof." in description | A credential mismatch; must not be guessed |
| `dr-ayman-juneid` slug vs "Dr. Ayman Gunaid" title | Two romanisations of one name |
| `dr-ahmed-samih-el-ashra` slug vs "Ahmed Sameh Al-Ashra" title | Same |
| Techne Summit title says 2023, slug says 2024 | Factual date |
| `dr-tarek-el-desoky` — description is only the doctor's name | Needs a real description written |
| ~12 descriptions that just repeat the title | Need real copy; padding them would mean inventing claims |
| Procedure pages using condition language ("symptoms, causes") | Reword: lip fillers and scar revision have indications, not symptoms |
| Orphan `Test` SEO record (9 rows, `seo_id 8e0a15d0…`) | No entity references it, so nothing is broken — but it is junk. Deleting data is your call. |
| `Sharm-El Sheikh` / `Neuro spine` brand spellings | English rows keep the odd spelling; translated rows were normalised, so they now differ |
