# Macrocare — Content Queue (generated 2026-08-16)

Published catalog items that have **real live providers** but under 500 characters of unique
prose (description + symptoms/causes + diagnosis/treatment). Each already renders a working
page with its provider list and prices.

> **Correction:** an earlier version of this file ranked Consultation (98 providers) and
> Intensive care (36) at the top. Both are app-only kinds — no amount of copy will ever put
> them in the sitemap. The list below is split accordingly, because effort spent on the
> second table buys nothing in search.

## Copy unlocks indexing — 72 items

These are website-visible kinds (treatment · diagnostic · service). The thin-content gate
(`MIN_UNIQUE_CHARS = 500`) is the only thing holding each out of the sitemap, and it re-admits
a page automatically once the text exists. No code change needed.

| Live providers | Item | Category | Kind | Chars today |
|---|---|---|---|---|
| 35 | Lab testing (`lab-testing`) | advanced-diagnostics | diagnostic | 11 |
| 19 | X-Ray (`x-ray`) | advanced-diagnostics | diagnostic | 0 |
| 16 | Physiotherapy (`physiotherapy`) | rehabilitation-therapy | treatment | 13 |
| 11 | Interventional Radiology (`interventional-radiology`) | advanced-diagnostics | treatment | 0 |
| 11 | Electrocardiogram (ECG) (`electrocardiogram-ecg`) | advanced-diagnostics | diagnostic | 0 |
| 11 | Echocardiography (`echocardiography`) | advanced-diagnostics | diagnostic | 0 |
| 8 | Radiology Test (`radiology-test`) | advanced-diagnostics | diagnostic | 14 |
| 8 | Herniated Disc Surgery (Discectomy) (`herniated-disc-surgery-discectomy`) | orthopedics-and-joint-care | treatment | 0 |
| 7 | Spinal Decompression Surgery (`spinal-decompression-surgery`) | orthopedics-and-joint-care | treatment | 0 |
| 6 | Laser Lithotripsy (Endoscopic Stone Removal) (`laser-lithotripsy`) | advanced-surgery | treatment | 0 |
| 6 | Intracytoplasmic Sperm Injection (ICSI) (`intracytoplasmic-sperm-injection-icsi`) | fertility-and-reproductive-health | treatment | 0 |
| 5 | Robotic Surgery (`robotic-surgery`) | advanced-surgery | treatment | 0 |
| 5 | Peripheral Nerve Surgery (`peripheral-nerve-surgery`) | advanced-surgery | treatment | 0 |
| 5 | Liver Resection Surgery (Hepatectomy) (`liver-resection-surgery`) | advanced-surgery | treatment | 0 |
| 5 | Hemodialysis (`hemodialysis`) | advanced-surgery | treatment | 0 |
| 5 | Breast Reconstruction Surgery (`breast-reconstruction-surgery`) | cosmetic-and-aesthetic-procedures | treatment | 0 |
| 5 | Brain Aneurysm Embolization (Endovascular Coiling) (`brain-aneurysm-embolization`) | advanced-surgery | treatment | 0 |
| 4 | Home nursing (`home-nursing`) | medical-assistance-services | service | 12 |
| 4 | Doctor visit (`doctor-visit`) | medical-assistance-services | service | 12 |
| 4 | Varicocelectomy (`varicocelectomy`) | fertility-and-reproductive-health | treatment | 0 |
| 4 | Total Shoulder Replacement (`total-shoulder-replacement`) | orthopedics-and-joint-care | treatment | 0 |
| 4 | Penile Prosthesis Implantation (`penile-prosthesis-implantation`) | fertility-and-reproductive-health | treatment | 0 |
| 4 | Operative Hysteroscopy (`operative-hysteroscopy`) | fertility-and-reproductive-health | treatment | 0 |
| 4 | Heart Failure Management (`heart-failure-management`) | cardiology | treatment | 0 |
| 4 | Upper GI Endoscopy (Gastroscopy) (`gastrointestinal-endoscopy`) | advanced-diagnostics | diagnostic | 0 |
| 4 | Epilepsy Surgery (`epilepsy-surgery`) | advanced-surgery | treatment | 0 |
| 4 | Deep Brain Stimulation (DBS) (`deep-brain-stimulation-dbs`) | advanced-surgery | treatment | 0 |
| 4 | Benign Prostatic Hyperplasia (BPH) Treatment (`benign-prostatic-hyperplasia-treatment`) | advanced-surgery | treatment | 0 |
| 3 | Prostate Cancer Surgery (`prostate-cancer-surgery`) | oncology-cancer-treatments | treatment | 0 |
| 3 | PCL Reconstruction Surgery (`pcl-reconstruction-surgery`) | orthopedics-and-joint-care | treatment | 0 |
| 3 | Micro-TESE (Microdissection Testicular Sperm Extraction) (`micro-tese`) | fertility-and-reproductive-health | treatment | 0 |
| 3 | Kidney Cancer Surgery (`kidney-cancer-surgery`) | oncology-cancer-treatments | treatment | 0 |
| 3 | Intravitreal Injections (`intravitreal-injections`) | ophthalmology-and-vision-care | treatment | 0 |
| 3 | Hypertension Management (`hypertension-management`) | cardiology | treatment | 0 |
| 3 | Holter Monitoring (`holter-monitoring`) | advanced-diagnostics | diagnostic | 0 |
| 3 | Erectile Dysfunction Treatment (`erectile-dysfunction-treatment`) | fertility-and-reproductive-health | treatment | 0 |
| 3 | Dental Fillings (`dental-fillings`) | dental-care | treatment | 0 |
| 3 | Carpal Tunnel Release (`carpal-tunnel-release`) | orthopedics-and-joint-care | treatment | 0 |
| 3 | Cardiac Stress Test (`cardiac-stress-test`) | advanced-diagnostics | diagnostic | 0 |
| 3 | Breast Reduction (`breast-reduction`) | cosmetic-and-aesthetic-procedures | treatment | 0 |

_…and 32 more._

## Copy will NOT change search — 27 items

App-only kinds (`app_service`, `emergency`, `subscription`, products). They are excluded from
the website by `kind.is_website_visible`, not by their word count. Copy here is worth writing
only for the mobile app's own surfaces.

| Live providers | Item | Kind |
|---|---|---|
| 98 | Consultation (`consultation`) | app_service |
| 36 | Intensive care (`intensive-care`) | emergency |
| 6 | Heart attack (`heart-attack`) | emergency |
| 3 | Second Opinion (`second-opinion`) | app_service |
| 3 | Burns (`burns`) | emergency |
| 3 | Medical Center (`medical-center`) | property |
| 2 | Accidents (`accidents`) | emergency |
| 2 | Zinc Supplement (`zinc-supplement`) | medication |
| 2 | Vitamin C 1000mg Effervescent (`vitamin-c-1000-effervescent`) | medication |
| 2 | Panadol Extra (Paracetamol + Caffeine) (`panadol-extra`) | medication |
| 2 | Omega-3 Capsules (`omega-3-capsules`) | medication |
| 2 | Glucophage 1000mg (Metformin) (`glucophage-1000`) | medication |
| 2 | Fucidin Cream (Fusidic Acid) (`fucidin-cream`) | medication |
| 2 | Digital Thermometer (`digital-thermometer`) | device |
| 2 | Digital Blood Pressure Monitor (`digital-blood-pressure-monitor`) | device |

_…and 12 more._

## Why this is not auto-generated

These are YMYL medical pages. Generated clinical prose is a fabrication risk and needs a named
reviewer before publication — the same rule that blocks the Arabic clinical wave. The provider
lists, prices and destinations already on these pages are real.

## Where to write it

Directus → Catalog → open the item → **Translations** (en-US first): Description, Symptoms &
Causes, Diagnosis & Treatment. Unique text must exceed 500 characters; the page enters the
sitemap on the next revalidation.
