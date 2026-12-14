# Term check: IMT 600 CMS Medicare payment gap

Checked 2026-12-13. Every specialist term used in the report, dashboard guide, speaking draft and final deck was checked against CMS's own documentation (where CMS defines it) or published statistics and data-visualization sources. Where CMS has its own term, CMS's term wins. The notebooks in the GitHub repository (03, 04, 06) were read to confirm what each number actually is.

## Changed

| Term as used before | Now | Why (source) |
|---|---|---|
| "actual Medicare payments", "what Medicare pays" (payment index numerator) | **actual total payments** | The payment index is built from `Avg_Tot_Pymt_Amt` (notebook 04). CMS's data dictionary calls this "Average Total Payments" and says it includes the MS-DRG amount, teaching, DSH, capital and outlier payments **plus** beneficiary co-payments and deductibles and third-party payments. "Average Medicare Payments" is a different field (Medicare's share only). Source: CMS, Medicare Inpatient Hospitals by Provider and Service, Data Dictionary (May 2023). |
| "fence" / "Tukey's far-out fence" / "threshold" | **threshold**, defined once as the **upper outer fence** (Q3 + 3 × IQR) of Tukey's boxplot rule | "Fence" is the correct technical term, not jargon to avoid: NIST defines the upper inner fence as Q3 + 1.5 × IQR and the upper outer fence as Q3 + 3 × IQR, and a point beyond an outer fence is an "extreme outlier". "Far-out fence" was wrong. Keeping "threshold" in plain sentences is fine, since TIBCO's documentation also describes the outer fence as a threshold. Sources: NIST/SEMATECH e-Handbook 7.1.6; TIBCO Spotfire docs. |
| "residual" used for actual ÷ predicted | **residual = log(actual) − log(predicted)**; "% above predicted" = exp(residual) − 1 | Notebook 06 computes the threshold on the log-scale residuals `resid_after` and converts with exp(). Penn State STAT 501 defines a residual as observed minus fitted. |
| "residual plot" | **residuals vs fitted values plot** | Standard name for this diagnostic (Penn State STAT 501, 4.2). |
| "39% of the variation is between states" | **eta-squared (η²) = 39.1% of the variance in log(payment index)** | Notebook 06 computes between-state sum of squares ÷ total sum of squares of log(payment index), which is η² (SS_between / SS_total). Sources: Wikiversity / LibreTexts on eta-squared. |
| "bootstrap 95% CI" | **percentile bootstrap 95% CI (5,000 resamples)** | Notebook 06: `n_boot=5000`, 2.5th and 97.5th percentiles, which is the percentile method (MedCalc, Efron and Tibshirani 1993). |
| "Spearman correlations" | **Spearman's rank correlation (ρ)**, a measure of monotonic association | Wikipedia (Spearman's ρ); Loughborough statstutor. Used because the index is skewed. |
| "regress log(payment index) with robust (HC3) standard errors" | **ordinary least squares (OLS) with HC3 heteroskedasticity-consistent standard errors**; coefficients reported as **exp(b) − 1** | HC3 is from MacKinnon and White (1985); Long and Ervin (2000) recommend it. Notebook 06 reports `(np.exp(params) − 1) × 100`. |
| "weighting by discharges" | **weighted least squares (WLS)** | Standard name. |
| "k-means (k = 3) on wage, teaching, DSH" | **k-means on standardized factors; k chosen by average silhouette width (silhouette score)** | Notebook 06 standardizes the factors and picks k by `silhouette_score`. The silhouette was introduced by Rousseeuw (1987). |
| "P90/P10 spread" | **P90/P10 ratio** | The OECD's name for the 90th ÷ 10th percentile ratio. "Spread" stays as a plain-English word elsewhere. |
| "price markup, charges ÷ Medicare payments" | **markup ratio = average covered charges ÷ average total payments** | Matches the code (`Avg_Submtd_Cvrd_Chrg / Avg_Tot_Pymt_Amt`). CMS's term is "Average Covered Charges", and "markup ratio" is the usual literature term (e.g. JAMA Intern Med 2017; Bai and Anderson). |
| "uncompensated-care payment of more than $5,000 per claim" | **uncompensated care payment (UCP) per claim amount** | CMS Impact File field: "UCP and IHS/PR Supplemental Payment Per Claim Amount". |
| "outlier-payment share, 0.15 of federal payments" | **estimated operating outlier payment share (OUTFACT_F)** | Impact File: "Estimated operating outlier payments as a percentage of the provider's Federal operating IPPS payments". |
| "Traditional Medicare is 2% to 4% of inpatient days" | **Medicare days are 2% to 4% of total inpatient days** | Impact File "Medicare Percentage" = Medicare days as a percent of total inpatient days. It does not separate traditional Medicare from Medicare Advantage, so "traditional" was not supported. |
| "Maryland (own all-payer system)" | **Maryland's all-payer hospital rate-setting system, not the IPPS** | CMS: Maryland operates "the nation's only all-payer hospital rate regulation system" (Maryland All-Payer and Total Cost of Care Model pages). |
| "safety-net hospital" (used as if standard) | Kept, with a note that **no single standard definition exists**; here it labels the 10 public hospitals with large UCP per claim amounts | MedPAC (June 2022, Ch. 3) and JAMA Network Open (2025) show that definitions differ and pick out different hospitals. |
| Report, Deliverables: "four story points" | Two stories (Walkthrough 8, Complete edition 11) | Out of date. |

## Confirmed as already correct

| Term | Source |
|---|---|
| DRG (Diagnosis Related Group) | CMS term in the dataset (`DRG_Cd`). The system is MS-DRG. |
| Wage index, resident-to-bed ratio, IME, DSH patient percentage (CMS: Disproportionate Share Hospital Patient Percentage), cost-of-living adjustment, provider type 16/17 = Sole Community Hospital, 14/15 = Medicare-Dependent Hospital | FY 2024 IPPS Impact File variable descriptions |
| CCN, RUCA | CMS data dictionary |
| R² (share of variance in log(payment index) explained), VIF, Kruskal-Wallis, Mann-Whitney U, IQR, quartile, percentile, p-value | Standard statistics terms, used in their standard sense |
| Histogram, tile grid map, strip plot, dumbbell chart, ordered bar chart | FT Visual Vocabulary; Tableau |
| Variance inflation factor (VIF) and multicollinearity; "far below the commonly used cutoffs of 5 or 10" | VIF = 1 / (1 − R²) of one predictor regressed on the others; cutoffs of 5 or 10 are common (UW-Madison SSCC, Regression Diagnostics 7); Penn State STAT 501, 12.4 uses 4 (investigate further) and 10 (serious). O'Brien (2007) cautions that these are rules of thumb, so the wording says "commonly used", not a fixed rule. Added 2026-12-13 with the model-checks section. |
| Q-Q plot (residual normal quantile plot) | A plot of ordered residuals against theoretical normal quantiles; points off the straight line in the right tail mean a heavier right tail than normal (NIST/SEMATECH e-Handbook 1.3.3.21, Normal Probability Plot). Added 2026-12-13. |
| Medallion (bronze, silver, gold) lakehouse | Databricks' own term: bronze = raw ingestion, silver = cleaned and validated, gold = modeled for analysis (Databricks docs, "What is the medallion lakehouse architecture?"). Added 2026-12-13. |
| Star schema, fact table, dimension table | A fact table of measures linked by keys to dimension tables (Microsoft Learn, "Understand star schema"). Added 2026-12-13. |
| Payment-weighted vs hospital-weighted (mean ratio, each hospital counted once) | Plain-language descriptions of the two averages in notebooks 04 and 06; no special term needed. Added 2026-12-13. |

## Where the changes were made

- Final report: Google Doc (24 edits, all applied) and report.md
- Dashboard guide: Project (claude/dashboard-guide.md) and Drive
- Speaking draft: Google Doc (11 edits), Project and the .md file
- Final deck: 10 slides, including speaker notes
- Not changed: the Tableau captions. "39% of the variation is between states" and "Q3 + 3 x IQR" are correct as plain captions.
- 2026-12-13 follow-up (all findings from both earlier decks added to the final deck, report and speaking draft): new terms above checked; VIF wording now cites the 5 or 10 cutoffs (report, speaking draft, deck notes).
