# Medicare Claims Analytics in Databricks

A personal portfolio project that builds a claims analytics pipeline in Databricks using CMS synthetic Medicare data. It covers loading raw files, cleaning and data quality checks, analysis tables for cost, chronic conditions and readmissions, a HEDIS-style readmission measure, an automated job and a dashboard.

**All data is synthetic** (CMS DE-SynPUF). No real patient data, protected health information or employer data was used. The rates below show the methods, not real Medicare trends.

![Dashboard](images/dashboard.png)

## Data

[CMS 2008-2010 Data Entrepreneurs' Synthetic Public Use File (DE-SynPUF)](https://www.cms.gov/Research-Statistics-Data-and-Systems/Downloadable-Public-Use-Files/SynPUFs/DE_Syn_PUF), Sample 1:

| File | Rows loaded |
| --- | --- |
| Beneficiary summary, 2008 to 2010 (enrollment and chronic conditions) | 343,644 member-years |
| Inpatient claims | 66,773 |
| Outpatient claims | 790,790 |
| Prescription drug events (pharmacy claims) | 5,552,421 |

About 647 MB of raw CSV. Diagnosis codes are ICD-9 because the data covers 2008 to 2010.

## Tools

Databricks Free Edition, PySpark, Databricks SQL, Delta Lake, Unity Catalog (catalogs, schemas, volumes), Lakeflow Jobs and Databricks AI/BI dashboards.

## How it's built

The pipeline uses a medallion layout:

- **Bronze:** each raw CSV loaded as is into a Delta table, with the source file name and load time added.
- **Silver:** text converted to dates and numbers, columns renamed to plain names, chronic condition codes turned into 1/0 flags, and duplicate claims removed.
- **Gold:** summary tables for the dashboard (members and conditions by year, PMPM by setting, 30-day readmissions, top drugs by cost) plus data quality results.

| Notebook | What it does |
| --- | --- |
| `01_setup` | Creates the bronze, silver and gold schemas and the raw file volume |
| `02_bronze` | Loads the raw CSVs into Delta tables (PySpark) |
| `03_silver` | Cleans and standardizes members, inpatient, outpatient and pharmacy data (SQL) |
| `04_data_quality` | Checks missing values (PySpark) and logic rules (SQL) |
| `05_gold` | Builds the analysis tables (SQL) |
| `06_pcr_measure` | Builds a HEDIS-style Plan All-Cause Readmissions measure (SQL) |

## Automation

A Databricks job (`medicare_claims_pipeline`) runs the bronze, silver, data quality, gold and PCR measure notebooks in order, with each task waiting for the one before it. A full run on Dec 26, 2026 succeeded in 2 minutes 37 seconds, running 58 queries that read 43,919,681 rows and wrote 13,686,288.

![Job run](images/job_run.png)

## Data quality findings

- Removed 68 duplicate inpatient claim rows and 10,975 duplicate outpatient rows (about 1.4%). Pharmacy claims had no duplicates.
- The most incomplete key column was outpatient claim start date, missing on only 0.04% of claims.
- 117,726 pharmacy claims (2.1%) had a days supply of 0. None were missing. These were kept for cost and fill counts and would be excluded from any adherence measure.
- 2,561 outpatient and 55 inpatient claims had negative paid amounts. These were treated as claim adjustments and kept, so cost figures show net paid.
- No inpatient stays had a discharge date before the admit date, and every pharmacy claim matched a member in the enrollment file.

## Results

| Measure | 2008 | 2009 | 2010* |
| --- | --- | --- | --- |
| Members | 116,352 | 114,538 | 112,754 |
| Diabetes | 37.9% | 41.7% | 29.2% |
| Heart failure | 28.5% | 34.4% | 25.9% |
| Inpatient PMPM | $196.90 | $193.64 | $110.49 |
| Outpatient PMPM | $55.35 | $68.18 | $38.50 |
| Professional PMPM | $103.35 | $118.58 | $75.47 |
| Pharmacy PMPM | $154.50 | $130.33 | $77.89 |
| 30-day readmission rate | 15.2% | 7.7% | 4.3% |
| Readmission rate, members with heart failure | 16.5% | 9.2% | 5.5% |

Overall 30-day readmission rate for 2008 to 2010: 10.1% (6,709 readmissions out of 66,705 stays).

\*CMS notes that 2010 claim counts in DE-SynPUF are lower "due to attrition from death, and some effects of disclosure treatment." Across the full file, 2010 has about half the inpatient claims of 2008, so 2010 figures are incomplete.

## HEDIS-style readmission measure (PCR)

The simplified readmission rate above was rebuilt to follow the main rules of the HEDIS Plan All-Cause Readmissions (PCR) measure:

- Members 18 and older, reported by Medicare age band (18-44, 45-54, 55-64, 65-74, 75-84, 85+).
- Index stays discharged January 1 to December 1.
- Direct transfers (next admission 1 calendar day or less after discharge) merged into one stay, using a gaps-and-islands SQL pattern. 66,705 inpatient claims became 64,316 stays, 2,209 of them merged transfers.
- Same-day stays, deaths during the stay, and pregnancy or perinatal principal diagnoses excluded.
- Readmissions counted within 30 days of discharge, leaving out planned chemotherapy (ICD-9 V58.1) and rehabilitation (V57) stays.

| Year | Index stays | PCR observed rate | Simplified rate |
| --- | --- | --- | --- |
| 2008 | 23,320 | 14.3% | 15.2% |
| 2009 | 22,496 | 7.3% | 7.7% |
| 2010* | 13,164 | 4.1% | 4.3% |

The PCR rate is lower every year, mostly because direct transfers no longer count as readmissions. Across all three years: 58,980 index stays and a 9.4% observed rate. No age band was consistently highest.

Limits: official PCR reports observed vs. expected readmissions using NCQA risk weights, which aren't public, so only the observed rate is shown. There's no hospice data to apply the hospice exclusion, and planned stays are approximated with a few ICD-9 codes.

## Definitions

- **PMPM (per member per month):** total paid divided by member months. Medical settings use Part A coverage months. Pharmacy uses Part D coverage months.
- **30-day readmission (simplified):** an inpatient stay where the same member's next admission starts within 0 to 30 days of discharge. This is a simplified all-cause measure, not the official CMS readmission measure. It doesn't exclude planned readmissions or transfers.
- **Top drugs:** ranked by NDC code and total cost. The file has no drug names, and the synthetic codes may not match real drugs, so no drug names are given. The top 25 NDCs make up 0.3% of total pharmacy cost.

## Limitations

- The data is synthetic. CMS changed values to protect privacy, so rates and trends (for example, the drop in readmissions from 2008 to 2009) shouldn't be read as real Medicare results.
- 2010 data is incomplete, as noted above.
- The Step 7 readmission measure is simplified. The PCR version is closer to HEDIS but shows observed rates only, without risk adjustment.

## Screenshots

![Dashboard in the Databricks workspace](images/dashboard_full.png)
