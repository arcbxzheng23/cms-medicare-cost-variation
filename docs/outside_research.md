# Outside research (Weeks 8 to 10)

These are the published sources used to explain results that the data alone could not explain, to set the headline measures, to check statistical terms, and to choose the chart types. The full reference list is also in `reports/final_report.md` (Sources) and `dashboards/README.md` (Chart-choice sources). The wording for every specialist term is checked in `reports/term_check.md`.

## 1. The 27 hospitals still far above prediction

The after model leaves 27 of 2,476 hospitals more than 49% above their predicted payment index (Q3 + 3 × IQR of the log residuals). Fields in the FY 2024 IPPS Impact File, together with the sources below, sort them into three groups.

| Group | Hospitals (% above predicted) | Likely reason | How sure | Sources |
|---|---|---|---|---|
| Public safety-net (10) | Harris Health (TX, +499%); John H. Stroger Jr. Hospital (IL, +184%); Queens Hospital Center (NY, +132%); JPS Health Network (TX, +126%); Parkland Health and Hospital System (TX, +121%); Woodhull Medical and Mental Health Center (NY, +118%); Kings County Hospital Center (NY, +91%); University Health Truman Medical Center (MO, +70%); Contra Costa Regional Medical Center (CA, +54%); Elmhurst Hospital Center (NY, +50%) | All ten have an uncompensated care payment (UCP) per claim amount above $5,000 in the Impact File. CMS spreads each hospital's estimated yearly uncompensated-care amount over its fee-for-service stays, so a hospital with few stays gets a large add-on per stay. After subtracting the per-claim amount, 6 of 10 fall to or below prediction. | Strongly supported, not proven: no CMS document found says outright that the add-on is included in the payments in this data. | [HFMA, FY14 IPPS changes related to DSH uncompensated care payments](https://www.hfma.org/payment-reimbursement-and-managed-care/medicare-payment-and-reimbursement/20451/); [MedPAC, June 2026 Report, Ch. 4](https://www.medpac.gov/wp-content/uploads/2026/06/Jun26_Ch4_MedPAC_Report_To_Congress_SEC.pdf); [ResDAC, DRG Price Amount](https://resdac.org/cms-data/variables/drg-price-amount); [MedPAC, June 2022 Report, Ch. 3: Supporting safety-net providers](https://www.medpac.gov/wp-content/uploads/2022/06/Jun22_Ch3_MedPAC_Report_to_Congress_SEC.pdf) |
| Sole Community / remote (10) | Memorial Hospital Los Banos (CA, +106%); Vail Health Hospital (CO, +104%); Los Alamos Medical Center (NM, +96%); Fairbanks Memorial Hospital (AK, +90%); Bartlett Regional Hospital (AK, +85%); Central Peninsula General Hospital (AK, +66%); St. John's Medical Center (WY, +63%); Maui Memorial Medical Center (HI, +60%); Flagstaff Medical Center (AZ, +55%); Kona Community Hospital (HI, +50%) | All ten are Sole Community Hospitals in the Impact File (provider type 16 or 17), which can be paid on their own historical costs when those are higher than the standard rate. Five are in Alaska or Hawaii, where CMS also applies a cost-of-living adjustment to the non-labor share (Impact File factors 1.22 to 1.25). | Likely explanation; the special payment is not in the model. | [MedPAC, Payment Basics: Critical Access Hospitals (Oct 2024)](https://www.medpac.gov/wp-content/uploads/2024/10/MedPAC_Payment_Basics_24_CAH_FINAL_SEC.pdf); [CMS, Acute Inpatient PPS](https://cms.gov/medicare/payment/prospective-payment-systems/acute-inpatient-pps) |
| Kaiser hospitals in California (7) | Kaiser Foundation Hospital San Francisco (+91%), Santa Clara (+88%), Downey (+76%), Roseville (+71%), Manteca (+61%), South San Francisco (+60%), Walnut Creek (+58%) | All 23 Kaiser hospitals in the frame are paid above prediction (median +39.6%). Medicare days are only 2% to 4% of their total inpatient days, and their estimated outlier payment share is high. | Open question: no published source found explains it. | [HCAI, Payment Arrangements in California's Commercial and Medicare Advantage Markets](https://hcai.ca.gov/visualizations/payment-arrangements-in-californias-commercial-and-medicare-advantage-markets); [HCAI, Kaiser Foundation Hospital South San Francisco profile](https://hcai.ca.gov/facility/kaiser-foundation-hospital-south-san-francisco/) |

Data-quality footnote: Queens Hospital Center is coded non-profit in the CMS hospital file, but NYC 311 lists it among the city's 11 public hospitals ([NYC 311, Public hospitals](https://portal.311.nyc.gov/article/?kanumber=KA-02793)). It is left as coded and logged as DQ-28.

## 2. Payment rules behind the model

- [CMS, Acute Inpatient PPS](https://cms.gov/medicare/payment/prospective-payment-systems/acute-inpatient-pps): wage index, indirect medical education (teaching) and disproportionate share (DSH) adjustments, and the Alaska and Hawaii cost-of-living adjustment.
- [CMS, Maryland Total Cost of Care Model](https://www.cms.gov/priorities/innovation/innovation-models/md-tccm): why the 44 Maryland hospitals are outside the IPPS and have no payment index.
- CMS, FY 2024 IPPS Final Rule Impact File and variable descriptions; Medicare Inpatient Hospitals by Provider and Service data dictionary, technical specifications and methodology (CMS data documents, in the project files).

## 3. Headline measures (spread before and after adjustment)

The headline measures follow published work on Medicare variation, which reports the spread before and after adjustment:

- [MedPAC, Regional Variation in Medicare Service Use (January 2011)](https://www.medpac.gov/wp-content/uploads/import_data/scrape_files/docs/default-source/reports/Jan11_RegionalVariation_report.pdf)
- [Gottlieb DJ et al., Prices Don't Drive Regional Medicare Spending Variations, Health Affairs 29(3), 2010](https://pmc.ncbi.nlm.nih.gov/articles/PMC2919810)
- [OECD, Income inequality (P90/P10 definition)](https://data.oecd.org/inequality/income-inequality.htm)

## 4. Statistical methods and terms

- [NIST/SEMATECH e-Handbook 7.1.6, What are outliers in the data?](https://itl.nist.gov/div898/handbook/prc/section1/prc16.htm): inner and outer fences; the Q3 + 3 × IQR threshold is the upper outer fence.
- [NIST/SEMATECH e-Handbook 1.3.3.21, Normal Probability Plot](https://www.itl.nist.gov/div898/handbook/eda/section3/normprpl.htm): reading the residual Q-Q plot.
- MacKinnon JG, White H. Some heteroskedasticity-consistent covariance matrix estimators with improved finite sample properties. Journal of Econometrics 29(3), 1985 (HC3 standard errors).
- [Long JS, Ervin LH. Using heteroscedasticity consistent standard errors in the linear regression model. The American Statistician 54(3), 2000](https://jslsoc.sitehost.iu.edu/files_research/testing_tests/hccm/99TAS.pdf)
- [UW-Madison SSCC, Regression Diagnostics 7: No Multicollinearity](https://www.sscc.wisc.edu/sscc/pubs/RegDiag-Stata/no-multicollinearity.html): VIF cutoffs of 5 or 10.
- [Penn State STAT 501, 12.4 Detecting Multicollinearity Using Variance Inflation Factors](https://online.stat.psu.edu/stat501/lesson/12/12.4): VIF above 4 worth investigating, above 10 serious.
- Rousseeuw PJ. Silhouettes: a graphical aid to the interpretation and validation of cluster analysis. Journal of Computational and Applied Mathematics 20, 1987 (choosing k).
- [Databricks, What is the medallion lakehouse architecture?](https://docs.databricks.com/aws/en/lakehouse/medallion): bronze, silver and gold layers.
- [Microsoft Learn, Understand star schema and the importance for Power BI](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema): fact and dimension tables.

## 5. Chart choices (Tableau)

- [Financial Times, Visual Vocabulary](https://github.com/Financial-Times/chart-doctor/blob/main/visual-vocabulary/README.md) and the [EU Data Visualisation Guide summary](https://data.europa.eu/apps/data-visualisation-guide/visual-vocabulary)
- Cleveland WS, McGill R. Graphical perception: theory, experimentation, and application to the development of graphical methods. Journal of the American Statistical Association 79(387), 1984.
- [Tableau, How to use hex-tile maps to eliminate the Alaska effect](https://www.tableau.com/blog/viz-whiz-hex-tile-maps-64713)
- [Tableau, How to make tile grid maps in Tableau](https://www.tableau.com/blog/how-make-tile-grid-maps-tableau)
- [Tableau (Ryan Sleeper), How to make dumbbell charts in Tableau](https://www.tableau.com/about/blog/2016/10/how-make-dumbbell-charts-tableau-60319)
- [DataCamp, How to create dumbbell charts in Tableau](https://www.datacamp.com/tutorial/dumbbell-chart-tableau)
- [The Data School, How to create dumbbell charts in Tableau](https://www.thedataschool.co.uk/marcel-wiechmann/how-to-create-dumbbell-charts-in-tableau-a-step-by-step-guide)
- [Tableau whitepaper, Which chart or graph is right for you?](https://www.tableau.com/learn/whitepapers/which-chart-or-graph-is-right-for-you)
- [Penn State STAT 501, 4.2 Residuals vs. Fits Plot](https://online.stat.psu.edu/stat501/book/export/html/912)
- [Yellowbrick, Residuals Plot documentation](https://yellowbrick.readthedocs.io/en/v1.5/api/regressor/residuals.html)
