# Project data

All six files are public, hospital-level CSV downloads from the Centers for Medicare & Medicaid Services (CMS). No patient-level data are used. The raw CSVs are **not committed to Git** because of their size (the HCAHPS file alone is about 173 MB, over GitHub's 100 MB limit); see `.gitignore`. To reproduce the analysis, download each file into this folder using the exact filename below.

## Files to download

| # | Dataset | Save as | Rows | Where to find it |
|---|---|---|---:|---|
| 1 | Patient Survey (HCAHPS) – Hospital | `HCAHPS-Hospital.csv` | 512,209 | [Provider Data Catalog → Hospitals](https://data.cms.gov/provider-data/topics/hospitals) |
| 2 | Hospital General Information | `Hospital_General_Information.csv` | 5,435 | same catalog |
| 3 | Complications and Deaths – Hospital | `Complications_and_Deaths-Hospital.csv` | 95,740 | same catalog |
| 4 | Timely and Effective Care – Hospital | `Timely_and_Effective_Care-Hospital.csv` | 161,313 | same catalog |
| 5 | Medicare Spending Per Beneficiary – Hospital | `Medicare_Hospital_Spending_Per_Patient-Hospital.csv` | 4,623 | same catalog |
| 6 | Provider of Services File – Hospital & Non-Hospital Facilities (Q3 2026 release) | `POS_Hospital_and_Other_Q3_2026.csv` | 13,598 | [data.cms.gov → Provider of Services File – Quality Improvement and Evaluation System](https://data.cms.gov/provider-characteristics/hospitals-and-other-facilities/provider-of-services-file-quality-improvement-and-evaluation-system); choose the 2026-07-01 release. Direct CSV: <https://data.cms.gov/sites/default/files/2026-10/e5a8afbb-a1f4-4d3b-bdb9-3968e194da0e/Hospital_and_other.DATA.Q3_2026.csv> (rename after downloading) |

For files 1–5, use the **Hospital** version of each dataset, not the national or state summaries. Files 1, 2, 3 and 5 were downloaded on 2026-11-28; files 4 and 6 on 2026-11-29. CMS updates these catalogs regularly, so a later download may give slightly different numbers. `source_manifest.json` records each file's size and SHA-256 fingerprint; if your results differ, compare fingerprints first.

## What is used from each file

| File | Used for | Measure / column |
|---|---|---|
| HCAHPS | **Target:** overall hospital rating, linear mean score (0–100); defines the study hospitals (those with a numeric score) | `H_HSP_RATING_LINEAR_SCORE` → `HCAHPS Linear Mean Value` |
| General Information | Ownership, region (derived from state); hospital type is used only to describe missing data | `Hospital Type`, `Hospital Ownership`, `State` |
| Provider of Services | Beds, urban/rural, medical-school affiliation | `BED_CNT`, `CBSA_URBN_RRL_IND`, `MDCL_SCHL_AFLTN_CD` (1 major, 2 limited, 3 graduate, 4 none, per the CMS POS record layout). `PRVDR_NUM` is the hospital ID (= `Facility ID`). |
| Complications and Deaths | Hospital-wide mortality, patient-safety composite | `Hybrid_HWM`, `PSI_90` |
| Timely and Effective Care | Sepsis care compliance, concurrent opioid prescribing, ED time | `SEP_1`, `SAFE_USE_OF_OPIOIDS`, `OP_18b` |
| Medicare Spending | Spending per patient relative to the national median | `MSPB-1` |

## Reporting periods

| Measure | Period |
|---|---|
| Satisfaction target (HCAHPS) | 01/01/2025 – 12/31/2025 |
| Sepsis care, opioid prescribing, ED time | 01/01/2025 – 12/31/2025 |
| Hospital-wide mortality (Hybrid_HWM) | 07/01/2024 – 06/30/2025 |
| PSI 90 | 07/01/2023 – 06/30/2025 |
| Medicare spending (MSPB-1) | 01/01/2024 – 12/31/2024 |
| Provider of Services | facility records as of the Q3 2026 release |
