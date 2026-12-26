# Medicare Claims Analytics in Databricks

A personal portfolio project that builds a claims analytics pipeline in Databricks using CMS synthetic Medicare data. It covers loading raw files, cleaning and data quality checks, analysis tables for cost, chronic conditions and readmissions, a HEDIS-style readmission measure, an automated job and a dashboard. A second part uses real, public CMS Part D data to analyze national drug-cost trends from 2013 to 2024 in Python.

**The claims pipeline uses synthetic data** (CMS DE-SynPUF), so its rates show the methods, not real Medicare trends. The Part D section uses real CMS public data that is summarized by drug and state, with no patient-level records. No protected health information or employer data was used anywhere.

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

Part D analysis: [Medicare Part D Prescribers by Geography and Drug](https://data.cms.gov/provider-summary-by-type-of-service/medicare-part-d-prescribers/medicare-part-d-prescribers-by-geography-and-drug), 2013 to 2024. That's 12 yearly files (about 175 MB) with 1,351,209 rows, each one drug at the national or state level.

## Tools

Databricks Free Edition, PySpark, Databricks SQL, Delta Lake, Unity Catalog (catalogs, schemas, volumes), Lakeflow Jobs, Databricks AI/BI dashboards, pandas and matplotlib.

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
| `07_partd_trend` | Loads, cleans and analyzes 12 years of real Part D data (Python / PySpark, pandas, matplotlib) |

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

## Real-data analysis: Medicare Part D drug costs, 2013 to 2024

Written fully in Python (PySpark). A reusable function reads each yearly file, `unionByName` stacks the 12 years even where column order differs, and the data moves through bronze, silver and gold tables like the claims pipeline.

**Quality checks:** row counts by year (106,757 in 2013 to 117,661 in 2024). CMS suppresses beneficiary counts between 1 and 10, which left 17 to 19% of beneficiary values blank each year. These were kept as nulls, not zeros, so they don't pull totals down. No drug cost values were blank, and no drug appeared twice for the same place and year.

| Measure (national) | 2013 | 2024 | Change |
| --- | --- | --- | --- |
| Total gross drug cost | $103.7B | $288.6B | +178% |
| Claims | 1.37B | 1.71B | +25% |
| Cost per claim | $75.73 | $168.65 | +123% |
| Opioid share of claims | 5.84% | 3.54% | -2.3 points |

- **Spending grew far faster than use.** Claims rose 25% while cost per claim more than doubled. The biggest yearly jumps were 2014 (+17.1%) and 2023 (+14.7%), and growth slowed to 4.6% in 2024.
- **A few newer drugs drive the growth.** Apixaban was the top drug in 2024 at $20.8B, up 184% from 2019. Semaglutide grew from $0.55B to $15.2B over the same 5 years, and tirzepatide, which wasn't on the market in 2019, reached $6.3B. The top 10 drugs made up about 31% of 2024 cost.
- **Opioid claims fell steadily**, from 5.8% to 3.5% of all Part D claims. Antibiotic (4.1% to 4.4%) and antipsychotic (1.9% to 1.7%) shares changed little.
- **California costs more per claim.** California was above the national average every year ($179.82 vs $168.65 in 2024), while Pennsylvania stayed within about $4 of the national figure throughout.

![Part D cost per claim, US, California and Pennsylvania](images/partd_trend.png)

Limits: costs are gross and don't reflect manufacturer rebates, so real net spending is lower. CMS changed some methods over the years, so small year-to-year differences should be read with care. A claim can be any days supply, so cost per claim isn't the same as cost per 30-day fill.

## Definitions

- **PMPM (per member per month):** total paid divided by member months. Medical settings use Part A coverage months. Pharmacy uses Part D coverage months.
- **30-day readmission (simplified):** an inpatient stay where the same member's next admission starts within 0 to 30 days of discharge. This is a simplified all-cause measure, not the official CMS readmission measure. It doesn't exclude planned readmissions or transfers.
- **Top drugs:** ranked by NDC code and total cost. The file has no drug names, and the synthetic codes may not match real drugs, so no drug names are given. The top 25 NDCs make up 0.3% of total pharmacy cost.

## Limitations

- The claims pipeline data is synthetic. CMS changed values to protect privacy, so rates and trends (for example, the drop in readmissions from 2008 to 2009) shouldn't be read as real Medicare results.
- 2010 data is incomplete, as noted above.
- The Step 7 readmission measure is simplified. The PCR version is closer to HEDIS but shows observed rates only, without risk adjustment.

## Screenshots

![Dashboard in the Databricks workspace](images/dashboard_full.png)
