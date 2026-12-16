# CMS Medicare Inpatient Cost Variation

**For which hospital procedures does cost vary most in ways that quality and ownership do not explain, and where should a health system and payer look for savings?**

An end-to-end lakehouse analytics project on two joined CMS datasets (Medicare inpatient payments and hospital quality and ownership): a medallion (Bronze, Silver, Gold) pipeline in Databricks with Delta Lake and Spark SQL, descriptive and diagnostic analysis in Python, an interactive Tableau dashboard, and a written findings report.

IMT 600 Independent Study, Autumn 2026 · Pin-Chu (Ben) Cheng · Faculty supervisor: Steven Gustafson

---

## Research questions and hypotheses

From the approved IMT 600 proposal. The data will refine these.

1. For which hospital procedures does cost vary most in ways that quality and ownership do not explain?
2. Where should a health system and payer look for savings?

| ID | Hypothesis | Status |
|---|---|---|
| H1 | Cost varies more by hospital than by region or severity | Supported (Weeks 6 to 7): 39% of the variation in log payment index is between states (95% CI 35% to 45%) and 61% is between hospitals in the same state |
| H2 | Higher-cost hospitals do not have higher quality ratings | Supported (Weeks 6 to 7): star-rating groups differ only slightly (medians 0.94 to 1.03; Spearman rho -0.08, 95% CI -0.12 to -0.04) and the gaps largely disappear once wage, teaching and DSH are accounted for |
| H3 | For-profit hospitals show higher charge-to-payment markups | Supported (Weeks 6 to 7): median markup 6.6x for-profit vs 4.0x non-profit and 3.3x government (Kruskal-Wallis p < 0.001), yet for-profit hospitals have the lowest payment index (0.94) |
| H4 | Rural and urban hospitals differ in cost for the same procedure | Mixed (Weeks 6 to 7): no clear difference for the typical hospital (medians 0.99 vs 0.98, Mann-Whitney p = 0.06); the average urban hospital is paid 5.7% more (95% CI 3.2% to 8.2%), driven by a small group of high-index urban hospitals. Raw gap 41%, payment-weighted 11% (Week 4) |

## Data sources

### 1. Medicare Inpatient Hospitals, by Provider and Service (cost data)

| | |
|---|---|
| Dataset | CMS *Medicare Inpatient Hospitals, by Provider and Service* |
| Data year | 2024 (release RY26) |
| File | `MUP_INP_RY26_P03_V10_DY24_PrvSvc.CSV` |
| Grain | One row = one hospital (CCN) x one MS-DRG |
| Size | 145,879 rows x 15 columns |
| Coverage | Original Medicare Part A (fee-for-service) inpatient claims only. Excludes Medicare Advantage, Medicaid, private insurance, and uninsured patients. |
| Suppression | CMS suppresses any hospital x DRG cell with fewer than 11 discharges, so low-volume combinations are absent, not zero. |

The raw file is **not committed** to this repo. To reproduce:
1. Download the 2024 CSV from data.cms.gov (Medicare Inpatient Hospitals, by Provider and Service).
2. Save it as `data/raw/MUP_INP_RY26_P03_V10_DY24_PrvSvc.CSV` for local profiling.
3. Upload the same file to the Databricks volume described below.

### 2. Hospital General Information (hospital attributes)

| | |
|---|---|
| Dataset | CMS Provider Data Catalog, *Hospital General Information* (dataset `xubh-q36u`) |
| Snapshot | CMS archived snapshot of 2024-10-30, inside the claims year (DQ-24) |
| File | `Hospital_General_Information_2024-10-30.csv` (renamed from `Hospital_General_Information.csv` inside the archive) |
| Grain | One row = one hospital (`Facility ID` = CCN) |
| Size | 5,394 rows x 39 columns |
| Used for | Ownership, hospital type, emergency services, overall star rating (1 to 5 or Not Available) |
| Join | `Facility ID` = `ccn`, both 6-character text. 2,899 of 2,906 inpatient hospitals match (DQ-25) |

Download `hospitals_2024-10-30.zip` from the CMS Provider Data Catalog hospitals archive (data.cms.gov/provider-data/archived-data/hospitals), extract `Hospital_General_Information.csv`, rename it as above, and upload it to the same Databricks volume.

## Architecture

```
Inpatient CSV (data.cms.gov)                 Hospital General Information CSV (Provider Data Catalog)
   │  upload                                    │  upload
   ▼                                            ▼
/Volumes/workspace/cms/raw/                  landing zone (Unity Catalog volume, both files; 2024-10-30 snapshot)
   │  01_bronze_ingest.py                       │  05_hospital_info.ipynb
   ▼                                            ▼
bronze_cms_inpatient                         bronze_hospital_info           Bronze: raw, all STRING, + lineage
   │  02_silver_transform.py                    │  05_hospital_info.ipynb
   ▼                                            ▼
silver_cms_inpatient                         silver_hospital_info           Silver: typed, cleaned
   │  03_gold_star_schema, 04_gold_aggregates   │  05_hospital_info.ipynb
   ▼                                            ▼
gold_* star schema and aggregates  ◄── ccn ──  gold_dim_hospital_profile    Gold: joined on CCN
   │
   ├──► Python analysis: H1 to H4 tests, before/after regression, clusters, exports (06_python_analysis.ipynb, Weeks 6 to 7)
   ├──► Tableau Public dashboards: Walkthrough and Complete edition (Weeks 8 to 10)
   ├──► Outside research on the 27 hospitals left over (Weeks 8 to 10)
   └──► Final report, term check and final slide deck (Weeks 8 to 10)
```

## Repository layout

```
cms-medicare-cost-variation/
├── README.md
├── .gitignore
├── notebooks/          Databricks notebooks (01 and 02 as source .py, 03 onward as .ipynb; 03 to 06 saved with outputs; importable via Repos)
│   ├── 01_bronze_ingest.py
│   ├── 02_silver_transform.py
│   ├── 03_gold_star_schema.ipynb
│   ├── 04_gold_aggregates.ipynb
│   ├── 05_hospital_info.ipynb       Second dataset: Bronze, Silver, Gold join (Week 5)
│   └── 06_python_analysis.ipynb     H1 to H4 tests, before/after regression, clusters, exports (Weeks 6 to 7)
├── scripts/            Local Python utilities
│   └── profile_raw_csv.py
├── docs/               Project documentation
│   ├── data_profiling_notes.md
│   ├── data_quality_log.md
│   ├── gold_build_log.md
│   ├── silver_cleaning_log.md
│   ├── outside_research.md       Published sources behind the 27-hospital groups, measures, methods and charts (Weeks 8 to 10)
│   ├── run_evidence/   HTML exports of each Databricks notebook run, with all outputs (01 to 06)
│   └── profile_output.json
├── data/raw/           Local copies of both source CSVs (git-ignored)
├── dashboards/         Tableau guide (README.md) with both story links, and 11 screenshots (Weeks 8 to 10)
└── reports/            Final report, term check, final slide deck (PDF) and headline numbers card (Weeks 8 to 10)
```

## Bronze layer

**Purpose.** Land the source file exactly as received so every later layer can be rebuilt from it. Bronze does no cleaning, no type conversion, and no filtering.

**Table.** `workspace.cms.bronze_cms_inpatient` (Delta)

| Column(s) | Type | Notes |
|---|---|---|
| 15 source columns | STRING | Names and values exactly as in the CSV header and rows |
| `_corrupt_record` | STRING | Holds any line Spark could not parse. Expected to be all NULL. |
| `_ingest_ts` | TIMESTAMP | When the load ran |
| `_source_file` | STRING | Path of the file each row came from |

**Design choices.**
- *Everything as STRING.* Type inference can silently turn codes like ZIP `01234` or FIPS `01` into integers and drop the leading zero. Casting is a Silver decision, made explicitly and logged.
- *Explicit schema with `_corrupt_record` (PERMISSIVE mode).* Malformed lines are kept and flagged instead of dropped.
- *Full refresh (`overwrite`).* The source is a single annual file, so re-running the notebook produces an identical table. Delta keeps the history of each write (`DESCRIBE HISTORY`).
- *Validation in the notebook.* Asserts check row count, column count, all-string types, and zero corrupt records, and Spark-side profiling cross-checks the local profile in `docs/data_profiling_notes.md`.

**Run it.**
1. In Databricks (Free Edition), connect this repo under *Workspace > Repos* (or import `notebooks/01_bronze_ingest.py`).
2. Run the first two cells to create the `workspace.cms` schema and the `raw` volume.
3. Upload the CSV to *Catalog > workspace > cms > Volumes > raw*.
4. Run all remaining cells. All asserts should pass.
5. Then open `notebooks/02_silver_transform.py` and use *Run all* (it defines a temporary SQL function that later cells need).

## Silver layer

**Purpose.** Turn Bronze's raw strings into a typed, cleaned, analysis-ready table at the same grain, without dropping any rows.

**Table.** `workspace.cms.silver_cms_inpatient` (Delta), built by `notebooks/02_silver_transform.py` in Spark SQL.

| Group | Columns |
|---|---|
| Keys and codes (STRING) | `ccn`, `drg_cd`, `state_abbr`, `state_fips`, `zip5`, `ruca_code`, `ccn_facility_suffix` |
| Descriptive text (cleaned) | `provider_name`, `provider_street_addr`, `provider_city`, `ruca_desc`, `drg_desc` |
| Measures | `tot_discharges` (INT); `avg_submitted_charge`, `avg_total_payment`, `avg_medicare_payment` (DECIMAL(18,7)) |
| Derived totals | `tot_submitted_charge`, `tot_total_payment`, `tot_medicare_payment` (average x discharges) |
| Derived ratios | `markup_ratio` = charge / total payment; `medicare_share` = Medicare payment / total payment |
| Groupings and flags | `ruca_primary`, `ruca_group`, `urban_rural`, `is_maryland`, `is_markup_below_1` |
| Lineage | `_bronze_ingest_ts`, `_source_file`, `_silver_processed_ts` |

**Design choices.**
- *No rows removed.* Problem rows are flagged, so totals always reconcile to Bronze.
- *Weighted roll-ups only.* Values are averages, so every aggregate uses `SUM(tot_x) / SUM(tot_discharges)`.
- *Maryland flagged.* Its all-payer waiver makes charges close to payments (markup about 1.1 vs 5.2 elsewhere).
- *Delta CHECK constraints* enforce the discharge floor of 11, positive amounts, Medicare ≤ total payment, and code formats.
- *32 validation checks* reconcile Spark's output to values computed independently in pandas.

Every transformation is listed in [`docs/silver_cleaning_log.md`](docs/silver_cleaning_log.md).

## Gold layer

**Purpose.** Reshape Silver into a star schema for analysis and Tableau, and add the per-DRG benchmarks, hospital deviation scores and data quality flags that need aggregation across rows.

**Tables.** All Delta, built by `notebooks/03_gold_star_schema.ipynb` in Spark SQL.

| Table | Grain | Rows | Contents |
|---|---|---|---|
| `gold_dim_hospital` | One row per hospital (CCN) | 2,906 | Name, street, city, state, ZIP, RUCA code and description, `urban_rural`, `is_maryland` |
| `gold_dim_drg` | One row per DRG | 540 | `drg_cd`, `drg_desc` |
| `gold_fact_inpatient` | Hospital x DRG | 145,879 | Discharges, average and total charges and payments, `markup_ratio` |
| `gold_drg_benchmark` | One row per DRG, Maryland excluded | 539 | `n_hospitals`; median, Q1 and Q3 of `avg_total_payment`; `is_thin_drg` (fewer than 30 hospitals) |
| `gold_hospital_drg_deviation` | Hospital x DRG | 145,878 | `payment_ratio` (payment / DRG median), quartiles, `is_thin_drg`, `is_payment_outlier` (above Q3 + 3 x IQR, non-thin DRGs only) |
| `gold_hospital_drg_count` | One row per hospital | 2,906 | `n_drgs`, `is_low_drg_hospital` (fewer than 5 DRGs) |

**Design choices.**
- *Keys checked first.* Profiling cells confirm one row per hospital x DRG, one set of attributes per CCN, one description per DRG code, and no nulls in the hospital attributes.
- *Benchmark = plain median of total payment, Maryland excluded.* Each hospital counts once, and Maryland's all-payer waiver would distort the typical price. Maryland hospitals are still scored against the non-Maryland median.
- *Deviation as a ratio.* A `payment_ratio` of 1.25 means 25% above the DRG's typical payment, which is comparable across cheap and expensive DRGs.
- *Flags, not deletions.* Thin DRGs (229 of 539), low-DRG hospitals (370 of 2,906) and payment outliers (2,358 rows) are flagged so later analysis can filter them.
- *Sensitivity checks.* A thin-DRG cutoff of 10 leaves 149 thin DRGs, and 1.5 x IQR flags 7,572 outliers; the main rules were kept.

DRG 950 is reported only by Maryland hospitals, so it has no benchmark and drops out of the deviation table (DQ-22). Every Gold decision is recorded in [`docs/data_quality_log.md`](docs/data_quality_log.md) (DQ-14, DQ-16, DQ-17, DQ-22), and every build step and validation result is listed in [`docs/gold_build_log.md`](docs/gold_build_log.md).

### Week 4 aggregates

Built in `notebooks/04_gold_aggregates.ipynb` on top of the star schema. The headline measure is a **case-mix-adjusted payment index**: actual total payment divided by expected payment, where expected = discharges x the DRG's national median payment. An index of 1.00 means paid the national median for that exact mix of DRGs.

| Table | Grain | Rows | Contents |
|---|---|---|---|
| `gold_dim_state` | One row per state (50 + DC) | 51 | Census region and division |
| `gold_state_summary` | One row per state | 51 | Volume, payment per discharge, weighted markup, expected payment, `payment_index` (NULL for Maryland), `is_small_state` |
| `gold_region_summary` | Division, region and national rows (`geo_level`) | 14 | Same measures via `GROUP BY ROLLUP`; Maryland excluded from the index only |
| `gold_hospital_index` | One row per non-Maryland hospital | 2,862 | Index, DRG count, Week 3 outlier-cell count and share, `is_low_drg_hospital`, `is_hospital_outlier` (above Q3 + 3 x IQR, at least 5 DRGs; 51 flagged) |
| `gold_ruca_summary` | RUCA group, urban/rural and national rows (`ruca_level`) | 9 | Same measures by rural/urban status, Maryland excluded |

Every table reconciles to the Silver totals to the cent. Key findings: state index ranges from 0.84 (AR) to 1.45 (NY); the 51 hospital outliers are almost all public safety-net systems; the urban payment premium falls from 41% raw to 11% after case-mix adjustment; and $8.6B (9.8% of non-Maryland payments) was paid above the state median for each DRG, much of it designed policy adjustment (DQ-23). Decisions, checks and findings are in Part 2 of [`docs/gold_build_log.md`](docs/gold_build_log.md).

## Hospital attributes layer (second dataset, Week 5)

**Purpose.** Add each hospital's ownership, type and overall star rating, so cost can be tested against quality and ownership (H2, H3) and used in the Weeks 6 to 7 regression. The second dataset goes through its own Bronze, Silver and Gold steps and meets the inpatient pipeline on `ccn`.

**Tables.** All Delta, built by `notebooks/05_hospital_info.ipynb` (Bronze in PySpark, Silver and Gold in Spark SQL).

| Table | Grain | Rows | Contents |
|---|---|---|---|
| `bronze_hospital_info` | One row per hospital in the CMS file | 5,394 | All 39 source columns as STRING with their original names, plus `_corrupt_record`, `_ingest_ts`, `_source_file` |
| `silver_hospital_info` | One row per hospital | 5,394 | `ccn`, `facility_name`, `state_abbr`, `hospital_type`, `hospital_ownership` (original), `ownership_group`, `has_emergency_services`, `star_rating` (INT), `rating_category` |
| `gold_dim_hospital_profile` | One row per inpatient hospital | 2,906 | The Silver attributes joined on `ccn`, plus `is_profile_matched`. Joins to `gold_dim_hospital` and `gold_hospital_index` on `ccn` |

**Design choices.**
- *Snapshot inside the claims year.* The CMS archived snapshot of 2024-10-30 is used instead of the current release, so CCNs and ratings describe hospitals as they were in 2024. It matches 2,899 of 2,906 inpatient hospitals, against 2,867 for the 2026 file (DQ-24).
- *Original column names kept in Bronze.* CMS names contain spaces and `/`, so the table uses Delta column mapping; Silver renames them to snake_case.
- *Ownership in four groups.* For-profit (Proprietary, Physician), Non-profit (three Voluntary non-profit values), Government (Local, Hospital District or Authority, State, Federal, Tribal) and Federal (VA/DoD), which has no inpatient claims. The original value stays in Silver.
- *Unrated is a category, not a gap.* "Not Available" ratings become `rating_category = 'Unrated'` with `star_rating` NULL, so no hospital is dropped from comparisons.
- *Unmatched hospitals kept.* The 7 inpatient hospitals with no match keep NULL attributes (NULL, not Unrated) and `is_profile_matched = false` (DQ-25).
- *Separate profile table.* `gold_dim_hospital` from notebook 03 is not modified, so every notebook can be rerun on its own.

**Result.** Every matched hospital is an Acute Care Hospital. Ownership: 1,875 non-profit, 631 for-profit, 393 government. Star ratings: 2,517 rated 1 to 5 (1: 250, 2: 529, 3: 750, 4: 677, 5: 311) and 382 Unrated. Profiling of the file is in section 10 of [`docs/data_profiling_notes.md`](docs/data_profiling_notes.md), and the decisions are in [`docs/data_quality_log.md`](docs/data_quality_log.md) (DQ-24, DQ-25).

## Python analysis (Weeks 6 to 7)

**The one question.** For a comparable mix of stays, why does Medicare pay some hospitals more than others, and how much of that gap is Medicare paying more by design (local wages, teaching, care for low-income patients)?

**Notebook.** `notebooks/06_python_analysis.ipynb` (pandas, NumPy, SciPy, statsmodels, scikit-learn on Databricks Serverless). It reads the Gold tables plus three columns of the CMS FY 2024 IPPS Final Rule Impact File (wage index, resident-to-bed ratio, DSH share), which is read directly in pandas rather than through Bronze/Silver/Gold because it is a set of control variables, not a core dataset. Analysis frame: 2,493 non-Maryland hospitals with at least 5 DRGs; models: 2,476 hospitals with complete attributes.

| Step | Cells | Result |
|---|---|---|
| Payment index spread | 4 | Median 0.988 (95% CI 0.978 to 0.995); mean 1.064; 47.1% of hospitals above 1.0 (CI 45.1% to 49.0%) |
| H1 to H4 | 5 to 8 | See the hypotheses table above |
| Factor scatter plots | 9 | Spearman rho with the index: wage index 0.60, teaching 0.43, DSH 0.42, markup -0.15 |
| Before vs after Medicare's adjustments | 10a, 10b | OLS on log(payment index), HC3 robust SEs. Before (rating, ownership, urban/rural, region): R² 0.27. After (+ wage, teaching, DSH): R² 0.69. Region and star-rating gaps largely disappear; government +11.7% to +5.4% and for-profit -5.4% to -3.4% remain; rural flips from -0.9% to +8.5% |
| Model checks | 10c | VIF 1.1 to 1.3; discharge-weighted WLS (R² 0.81) keeps the factor and for-profit results, while the government and rural premiums roughly halve |
| Hospitals left over | 10d | 27 hospitals paid more than 49% above their predicted index (residual above Q3 + 3 x IQR, same rule as Week 4); 28 of the 51 Week 4 outliers are explained by the adjustments |
| Clusters | 11 | k-means on wage, teaching and DSH, k = 3 by silhouette (0.519): Typical (1,886, median index 0.94), High-wage (346, 1.25), Teaching (244, 1.34) |
| Exports | 12, 13 | Delta tables `gold_python_hospital_results` (2,493 x 28) and `gold_python_before_after`; CSVs in `/Volumes/workspace/cms/exports/` including the 27-hospital research list |
| Slide figures | 14a to 14j | One chart per decision, saved as PNG in `/Volumes/workspace/cms/exports/figures/` |

Run evidence: [`docs/run_evidence/2026-11-23_06_python_analysis.html`](docs/run_evidence/2026-11-23_06_python_analysis.html). Decisions are in [`docs/data_quality_log.md`](docs/data_quality_log.md) (DQ-26 to DQ-28 and the Weeks 6 to 7 decision rows).

## Dashboards, outside research and final documentation (Weeks 8 to 10)

**Tableau Public** (workbook "CMS Medicare Payment Gap (IMT 600)", hidden from the profile, open by link). Two stories built on the same sheets:

- [Walkthrough](https://public.tableau.com/app/profile/ben.cheng1247/viz/CMSMedicarePaymentGapIMT600/WalkthroughwhatexplainsMedicaresinpatientpaymentgapandhowmuchisbydesign) (8 story points): the argument in order.
- [Complete edition](https://public.tableau.com/views/CMSMedicarePaymentGapIMT600/CompleteeditioneveryresultbehindMedicaresinpatientpaymentgap) (11 story points): every result, including the within-state spread, the cluster profiles and the safety-net check.

How to read each chart and why each chart type was chosen: [`dashboards/README.md`](dashboards/README.md). Screenshots: [`dashboards/screenshots/`](dashboards/screenshots/).

**Headline numbers** ([`reports/kpi_card.png`](reports/kpi_card.png)). Once Medicare's wage index, teaching and DSH adjustments are counted, the payment spread (P90/P10) falls from 1.65 to 1.28, R² rises from 0.267 to 0.694, and 27 of 2,476 hospitals remain more than 49% above prediction.

**Outside research** ([`docs/outside_research.md`](docs/outside_research.md)). Impact File fields and published sources sort the 27 hospitals left over into three groups: 10 public safety-net hospitals (large uncompensated-care add-ons per claim; strongly supported, not proven), 10 Sole Community or remote hospitals (can be paid on their own historical costs; 5 in Alaska or Hawaii with a cost-of-living adjustment), and 7 Kaiser hospitals in California (open question).

**Final documentation.**

- [`reports/final_report.md`](reports/final_report.md): the final report, with every result, test and confidence interval.
- [`reports/term_check.md`](reports/term_check.md): every specialist term checked against CMS documents and published statistics sources.
- [`reports/final_deck.pdf`](reports/final_deck.pdf): the final slide deck (29 slides) used for the final walkthrough.

## Weekly roadmap

| Week | Focus | Status |
|---|---|---|
| 1 | Environment + Git; Bronze ingest; profile all columns | Done (2026-10-08) |
| 2 | Silver: clean, type, markup ratio; data-quality log | Done (2026-10-08) |
| 3 | Gold star schema; per-DRG medians and hospital deviation | Done (2026-10-27) |
| 4 | Gold by state/region, hospital outliers, RUCA rural/urban | Done (2026-11-02) |
| 5 | Second dataset: Hospital General Information Bronze, Silver, and CCN join to Gold (completes LO1) | Done (2026-11-03) |
| 6 to 7 | Python: H1 to H4 hypothesis tests; before and after regression; model checks; residual-ranked hospitals; clusters | Done (2026-11-23) |
| 8 to 10 | Tableau Public dashboards (Walkthrough and Complete edition); outside research on the 27 hospitals left over; term check; final report and final slide deck | Done (2026-12-13) |
| 11 | Final walkthrough with supervisor (30-minute meeting) | Scheduled (2026-12-14) |

### Changes from the proposal

- **Second dataset integrated in Week 5** rather than Weeks 1 to 3. Weeks 1 to 4 built the full inpatient pipeline first; no result from those weeks depends on the second dataset, so nothing was rebuilt.
- **Case-mix-adjusted payment index added** (Week 4). Raw payment per discharge mixes hospital prices with the mix of procedures each hospital treats, so comparisons use actual vs expected payment.
- **Python analysis moved from Weeks 4 and 5 to Week 6.** The hypothesis tests (proposal Week 4) and the regression with residual ranking (proposal Week 5) both need ownership and star ratings, which were only joined in Week 5. Both now run in Week 6, about two weeks later than planned.
- **Sense-check conversations did not take place.** The proposal planned them for Week 6 and the revised roadmap moved them to Week 7, but they were not held.
- **Overall:** the deliverables and learning outcomes are the same as proposed; the delay is absorbed by combining the two Python weeks into Week 6 and running the conversations alongside the Tableau prototype.
- **Python analysis finished 2026-11-23**, about two weeks after the proposal's Week 6. The Tableau dashboard(s) and the written report follow in the next weeks.
- **Python analysis counted as Weeks 6 to 7, and the dashboards, outside research and final documentation as Weeks 8 to 10** (all finished 2026-12-13). The proposal's separate Tableau prototype, dashboard v2 and report draft weeks were combined into one block.
- **Two dashboards instead of one:** a Walkthrough story for the argument and a Complete edition for every result, built on the same sheets.
- **Outside research added** to explain the 27 hospitals the model leaves over, using Impact File fields and published CMS, MedPAC, HFMA, ResDAC and HCAI sources (`docs/outside_research.md`).
- **Term check added** on the supervisor's advice that statistical terms should be standard: every specialist term was checked against CMS documents and published sources (`reports/term_check.md`).
- **Regression framed as before vs after Medicare's adjustments.** The proposal's regression of cost on quality, ownership and location is the "before" model; the "after" model adds the FY 2024 wage index, teaching and DSH share from the IPPS Impact File, so the comparison shows which gaps Medicare's own payment rules explain. Residual ranking uses the after model.
- **Statistical confidence added throughout** on the supervisor's advice: medians and shares with 95% bootstrap CIs, rank-based tests (Kruskal-Wallis, Mann-Whitney, Spearman), and a discharge-weighted sensitivity check.
- **Hospital clusters added** (k-means on the three adjustment factors) to group hospitals for the dashboard; not in the proposal.
- **CCN normalization:** the proposal expected the inpatient file to have lost leading zeros. Reading every column as text in Bronze preserved them, and Silver enforces a 6-digit format (DQ-02), so the join needs no padding.

## AI assistance

This project uses Claude (Anthropic) as a coding and writing assistant. To be transparent about who did what:

| Week | Claude | Me (Ben Cheng) |
|---|---|---|
| 1 to 2 | Drafted the profiling script, Bronze and Silver notebooks, README and logs | Set up the GitHub repo, the Databricks Free Edition workspace, the `cms` schema and the landing volume; uploaded the source data; reviewed every drafted file line by line; ran both pipelines end to end and confirmed every Bronze check and all 32 Silver checks passed; decided and own the methodology recorded in the logs (all-STRING Bronze, no rows removed in Silver, weighted roll-ups, Maryland flagged) |
| 3 | Concept explanations, hints, code review; typed up documentation from my results | Wrote all Gold SQL myself: the star schema (`gold_dim_hospital`, `gold_dim_drg`, `gold_fact_inpatient`), DRG benchmarks, hospital deviation and DRG-count tables, with profiling checks before each build; chose the thin-DRG cutoff (30 hospitals), the minimum of 5 DRGs per hospital and the 3 x IQR outlier rule, and ran the sensitivity checks that justified them; debugged my own syntax and logic errors; renamed the notebook, fixed a table-name typo and exported the run evidence |
| 4 (2026-10-27) | Proposed the build plan and design questions; no code | Reviewed the plan against the project goals and set the Week 4 scope and table list |
| 4 (2026-11-02) | Example SQL for cells 2 to 17; from cell 18, hints, review, one skeleton (cell 27) and corrected lines when I was stuck (cells 20, 33); comment headers and documentation | Chose and own every design decision (case-mix-adjusted payment index, all benchmarks with a non-thin sensitivity check, hospital outlier rule, binary urban/rural headline, Census regions, Maryland handling); adapted, ran, debugged and verified every cell, including fixing syntax errors and restructuring check cells; wrote cells 18 onward myself (hospital index with a multi-key join that avoids fan-out, outlier thresholds, RUCA checks, sensitivity check, payment variation query); caught a misread in review; interpreted all results and findings |
| 5 (2026-11-02) | Compared the repo to my proposal; previewed the new file; drafted the revised roadmap, design questions, notebook 05 cells 1 to 4 and docs at my request | Made the approved proposal the roadmap and required both datasets; made every design decision (snapshot, unrated hospitals, ownership groups, unmatched hospitals, separate profile table); located and uploaded the data to Databricks; resolved a Git merge conflict between Databricks and GitHub without losing the Week 4 notebook |
| 5 (2026-11-03) | Found the 2024 snapshot at my request; fixed the Cell 4 write; updated cell headers; comment outlines, review and corrected lines when I was stuck (cells 8, 11a); typed up documentation | Chose to switch to the 2024 snapshot inside the claims year and to keep the 7 unmatched hospitals; wrote cells 5 to 11c myself: Bronze key checks, category profiles, join preview and unmatched list, the Silver table with ownership mapping and rating typing, the Gold hospital profile, and all row, key, mapping and rating checks; worked through my own errors (column vs text quoting, LIKE wildcards, CASE syntax, table aliases); moved the notebook to Serverless compute, ran and verified every cell, committed each stage, exported the run evidence and reviewed the documentation |
| 6 to 7 (2026-11-03 to 11-04) | Proposed the notebook outline and design questions; code skeletons with blanks for cells 0 to 2; review | Chose the outcome, models, estimation and exclusions; filled in and debugged cells 0 to 2 myself (loading the Gold tables, fixing DECIMAL types, reading the IPPS Impact File and checking the CCN match) |
| 6 to 7 (2026-11-18 to 11-23) | Cell structure with blanks for cells 3 to 11, with the error-prone parts written in (bootstrap loops, test and table helpers, regression formula, diagnostics, cluster scoring); wrote cells 12 and 13 and the figure cells 14 to 14j; reworded comments at my request; typed up documentation | Decided to keep the regression and framed it as before vs after Medicare's adjustments after the supervisor's feedback; chose H3 in full, the comparison groups, the outlier threshold and k = 3; filled in the data choices in cells 3 to 11, fixed my own errors (column names, typos), ran and checked every cell; wrote the notebook's title cell; exported the notebook and run evidence |
| 8 to 10 (2026-12-12 to 12-13) | Outside research: gathered the published articles and sources behind the 27-hospital groups, the measures, the methods and the chart choices (collected in `docs/outside_research.md`) | Built both Tableau Public dashboards myself: the Walkthrough and the Complete edition stories in the CMS Medicare Payment Gap workbook (`dashboards/` holds the guide and screenshots); read the articles Claude gathered and drafted the final report accordingly; made the final slide deck based on all the information |

All results in this repo come from runs I performed in Databricks; `docs/run_evidence/` holds the exported notebooks with their outputs.

## Data quality and methodology

See [`docs/data_quality_log.md`](docs/data_quality_log.md) for every known issue and how each layer handles it, and [`docs/data_profiling_notes.md`](docs/data_profiling_notes.md) for the column-by-column profile of the raw file.
