# Macrocare — Content Queue (generated 2026-08-16)

Published catalog items that have **real providers** but too little unique prose to be indexed.
Each renders a working page with a provider list and prices, and each is deliberately kept out
of the sitemap by the thin-content gate (`MIN_UNIQUE_CHARS = 500` across description,
symptoms/causes and diagnosis/treatment). Writing that copy is the single action that turns
each one into an indexable page — no code change required; the gate re-admits a page
automatically once the text exists.

**99 items are in this state.** Ordered by how many live providers already offer them —
the top of this list is where a paragraph of copy earns the most.

| Providers | Item | Category | Kind | Chars today |
|---|---|---|---|---|
| 98 | Consultation (`consultation`) | out-patient-services | app_service | 12 |
| 36 | Intensive care (`intensive-care`) | emergency | emergency | 14 |
| 35 | Lab testing (`lab-testing`) | advanced-diagnostics | diagnostic | 11 |
| 19 | X-Ray (`x-ray`) | advanced-diagnostics | diagnostic | 0 |
| 16 | Physiotherapy (`physiotherapy`) | rehabilitation-therapy | treatment | 13 |
| 11 | Interventional Radiology (`interventional-radiology`) | advanced-diagnostics | treatment | 0 |
| 11 | Electrocardiogram (ECG) (`electrocardiogram-ecg`) | advanced-diagnostics | diagnostic | 0 |
| 11 | Echocardiography (`echocardiography`) | advanced-diagnostics | diagnostic | 0 |
| 8 | Radiology Test (`radiology-test`) | advanced-diagnostics | diagnostic | 14 |
| 8 | Herniated Disc Surgery (Discectomy) (`herniated-disc-surgery-discectomy`) | orthopedics-and-joint-care | treatment | 0 |
| 7 | Spinal Decompression Surgery (`spinal-decompression-surgery`) | orthopedics-and-joint-care | treatment | 0 |
| 6 | Heart attack (`heart-attack`) | emergency | emergency | 12 |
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
| 3 | Second Opinion (`second-opinion`) | general | app_service | 14 |
| 3 | Burns (`burns`) | emergency | emergency | 5 |
| 3 | Prostate Cancer Surgery (`prostate-cancer-surgery`) | oncology-cancer-treatments | treatment | 0 |
| 3 | PCL Reconstruction Surgery (`pcl-reconstruction-surgery`) | orthopedics-and-joint-care | treatment | 0 |
| 3 | Micro-TESE (Microdissection Testicular Sperm Extraction) (`micro-tese`) | fertility-and-reproductive-health | treatment | 0 |
| 3 | Medical Center (`medical-center`) | — | property | 0 |
| 3 | Kidney Cancer Surgery (`kidney-cancer-surgery`) | oncology-cancer-treatments | treatment | 0 |
| 3 | Intravitreal Injections (`intravitreal-injections`) | ophthalmology-and-vision-care | treatment | 0 |
| 3 | Hypertension Management (`hypertension-management`) | cardiology | treatment | 0 |
| 3 | Holter Monitoring (`holter-monitoring`) | advanced-diagnostics | diagnostic | 0 |
| 3 | Erectile Dysfunction Treatment (`erectile-dysfunction-treatment`) | fertility-and-reproductive-health | treatment | 0 |
| 3 | Dental Fillings (`dental-fillings`) | dental-care | treatment | 0 |
| 3 | Carpal Tunnel Release (`carpal-tunnel-release`) | orthopedics-and-joint-care | treatment | 0 |
| 3 | Cardiac Stress Test (`cardiac-stress-test`) | advanced-diagnostics | diagnostic | 0 |

_…and 54 more._

## Why this is not auto-generated

These are YMYL medical pages. Generated clinical prose would be a fabrication risk and needs
a named reviewer before publication — the same rule that blocks the Arabic clinical wave.
The provider lists, prices and destinations on these pages are already real and already render.

## Where to write it

Directus → Catalog → open the item → the **Translations** panel (en-US first). Fill
Description, Symptoms & Causes, Diagnosis & Treatment. Total unique text must exceed 500
characters; the page enters the sitemap on the next revalidation.
