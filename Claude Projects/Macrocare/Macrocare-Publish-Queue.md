# Macrocare — Publish Queue (generated 2026-08-16)

Draft partners whose records are **complete**: they have a name, a real description, a
governorate, specialties, and at least one linked service. Nothing technical is missing —
publishing is a commercial decision (is the agreement signed?), so these are surfaced, not
published. Everything here is invisible to visitors today.

**26 of 46 draft partners are publish-ready.**

| Partner | Slug | Type | Governorate | Specialties | Services | Description |
|---|---|---|---|---|---|---|
| Andalusia Smouha Hospital | `andalusia-smouha-hospital` | hospital | alexandria | 46 | 38 | 5,043 chars |
| Andalusia Al-Maadi Hospital | `andalusia-al-maadi-hospital` | hospital | cairo | 48 | 37 | 3,829 chars |
| Andalusia Al-Shalalat Hospital | `andalusia-al-shalalat-hospital` | hospital | alexandria | 49 | 35 | 3,699 chars |
| Okba Bin Nafea Hospital | `okba-bin-nafea-hospital` | hospital | alexandria | 15 | 18 | 2,143 chars |
| Dr. Yasser El Meligy | `dr-yasser-el-meligy` | doctor | giza | 5 | 12 | 1,841 chars |
| Prof. Dr. Mohamed Hosni | `prof-dr-mohamed-hosni` | doctor | giza | 1 | 12 | 6,514 chars |
| Dr. Ahmed Rezk | `dr-ahmed-rezk` | doctor | cairo | 2 | 11 | 2,355 chars |
| Dr. Hassan El-Soweini | `dr-hassan-el-soweini` | doctor | cairo | 1 | 10 | 2,858 chars |
| Prof. Dr. Mahmoud Suleiman | `prof-dr-mahmoud-suleiman` | doctor | cairo | 1 | 10 | 2,570 chars |
| Dr. Raouf Mahmoud | `dr-raouf-mahmoud` | doctor | cairo | 1 | 9 | 1,902 chars |
| Dr. Mahmoud Youssef | `dr-mahmoud-youssef` | doctor | cairo | 3 | 9 | 2,349 chars |
| Dr. Amr Nagi | `consultant-of-orthopedic-surgery-joint-surgery-and-arthroscopy-lecturer-of-orthopedic-surgery-ain-shams-university-member-of-the-swiss-orthopedic-association-consultant-of-pelvic-fracture-surgery` | doctor | cairo | 3 | 9 | 4,371 chars |
| Dr. Hazem Abdel-Badie | `dr-hazem-abdel-badie` | doctor | giza | 2 | 8 | 2,156 chars |
| Dr. Sherif Sheta | `dr-amr-sheta` | doctor | giza | 1 | 8 | 6,613 chars |
| Dr. Maged Adel Abdelaziz | `dr-maged-adel-abdelaziz` | doctor | cairo | 1 | 7 | 1,867 chars |
| Dr. Mohamed Samir Qasim | `dr-mohamed-samir-qasim` | doctor | alexandria | 3 | 7 | 1,704 chars |
| Prof. Dr. Hazem Abdel Azim | `prof-dr-hazem-abdel-azim` | doctor | giza | 3 | 6 | 2,048 chars |
| Alnur Dental center | `alnur-dental-center` | dental_center | cairo | 1 | 6 | 561 chars |
| Prof. Dr. Hassan Mortada | `prof-dr-hassan-mortada` | doctor | giza | 1 | 6 | 6,033 chars |
| Shorouk Specialised Hospital (Swiss) | `shorouk-specialised-hospital-swiss` | hospital | cairo | 37 | 4 | 1,751 chars |
| Dr. Mohamed Alaa El-Din Habib | `dr-mohamed-alaa-el-din-habib` | doctor | cairo | 2 | 4 | 5,035 chars |
| Dr. Mahmoud Elalfy | `dr-mahmoud-elalfy` | doctor | cairo | 2 | 3 | 3,876 chars |
| Prof. Dr. Yousri El-Hawary | `prof-yousri-el-hawary` | doctor | cairo | 1 | 3 | 1,975 chars |
| Dr. Abdallah EL Asry | `dr-abdallah-el-asry` | doctor | cairo | 2 | 3 | 1,343 chars |
| Dr. Jörn-André Horaczek | `dr-andre-horaczek` | doctor | cairo | 2 | 1 | 1,874 chars |
| Dr. Jörn-André Horaczek | `dr-joern` | doctor | cairo | 2 | 1 | 1,874 chars |

## Checked before recommending this

- **Partner kind gate**: all 45 draft root partners are `care_provider` or `practitioner`, both
  `is_website_visible = true`. Publishing genuinely makes them visible — the status is the only
  thing holding them back. (Worth stating because the sibling content queue had exactly this trap:
  its top two entries could never be indexed, whatever was written for them.)
- **Prices that would go live**: one row needs fixing FIRST. `prof-dr-mohamed-al-sofy` lists a
  **$100,000 consultation** — `partners_catalog.price` is USD, so publishing that profile puts
  that figure on a live page and into the treatment's price range in search. Correct the price,
  then publish. No other draft partner carries an implausible price.

## How to publish
In Directus → Partners, use the **Draft / needs review** bookmark, open the row and set
Status to Published. The page goes live immediately; the sitemap picks it up within the hour.

## Not listed here
The other 20 drafts are missing at least one of: description, governorate,
specialties, or any linked service — publishing those would create a thin page.
