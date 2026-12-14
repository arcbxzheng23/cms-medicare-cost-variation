# What Explains Medicare's Inpatient Payment Gap, and How Much Is by Design?

IMT 600 Independent Study, Autumn 2026. Ben Cheng, UW Information School. Supervisor: Steven Gustafson.

## 1. Summary

Most of the variation in what hospitals are paid for the same mix of Medicare inpatient stays is by design. Once the wage index, teaching, and DSH adjustments are included, R² rises from 0.27 to 0.69 and the P90/P10 ratio falls from 1.65 to 1.28. However, 27 of 2,476 hospitals are still paid more than 49% above what the model predicts. Published sources and CMS's own Impact File point to specific payment rules for two of the three groups behind them: uncompensated-care payments for public safety-net hospitals, and the Sole Community Hospital rules for remote hospitals. The third group, seven Kaiser hospitals in California, remains an open question.

The four hypotheses from the proposal came out as follows. H1 (cost varies more by hospital than by region) is supported: 39% of the variance is between states and 61% within them. H2 (higher-cost hospitals do not have higher quality ratings) is supported: the index barely moves with star rating (ρ = −0.077). H3 (for-profit hospitals show higher markups) is supported: median markup 6.6× for-profit against 4.0× non-profit and 3.3× government, even though for-profit hospitals have the lowest payment index. H4 (rural and urban hospitals differ for the same procedure) is mixed: the typical urban and rural hospitals are paid alike, while the average urban hospital is paid 5.7% more. The proposal speaks of cost, but the data hold Medicare payments, so every test is on payments.

## 2. The question and the data

As set out in the proposal, the project asks what explains the gap in Medicare inpatient payments across hospitals, and how much of it is Medicare paying more on purpose.

All data were taken from public CMS files, linked by the hospital's CMS Certification Number (CCN):

- Medicare Inpatient Hospitals by Provider and Service: discharges, average covered charges, average total payments, and average Medicare payments by hospital and DRG.
- Hospital General Information (October 30, 2024 snapshot): ownership, star rating, location.
- FY 2024 IPPS Final Rule Impact File: each hospital's wage index, resident-to-bed ratio (teaching), DSH patient percentage, and other payment factors.

After excluding Maryland (paid under its own all-payer hospital rate-setting system rather than the IPPS) and hospitals with fewer than 5 DRGs, the analysis frame is 2,493 hospitals. Of these, 2,476 have complete factors and are used in the models (12 hospitals with an unknown urban or rural code, 1 with no Hospital General Information match and 4 newly opened hospitals without Impact File factors drop out).

| Step | Hospitals |
|---|---|
| All inpatient hospitals in the CMS file | 2,906 |
| Minus 44 Maryland hospitals (not paid under the IPPS) | 2,862 |
| Minus 369 hospitals with fewer than 5 DRGs (analysis frame) | 2,493 |
| Minus 17 hospitals missing a model variable (both models) | 2,476 |

In the analysis frame, 1,899 hospitals are urban, 582 rural and 12 unknown. By ownership, 1,679 are non-profit, 494 for-profit and 319 government (1 unmatched). By CMS overall star rating, 237 have 1 star, 490 have 2, 698 have 3, 646 have 4, 293 have 5 and 128 are unrated.

These are payments to hospitals for Medicare inpatient stays, not the hospitals' costs of providing care. The discussion below therefore speaks of payment variation and makes no claim about savings or waste.

## 3. Key terms

- **Payment index:** a hospital's actual total payments divided by its expected payment, which is what it would have been paid at the national median payment for each of its DRGs (the median across hospitals of CMS's Average Total Payments for the DRG, times the hospital's discharges in it). Total payments, as CMS defines them, include Medicare's payment, the patient's deductible and coinsurance, and any third-party payments. 1.0 means the hospital is paid like the typical hospital for the same mix of stays.
- **Markup ratio:** a hospital's total covered charges divided by its total payments, so it measures how far billed prices sit above what the hospital is paid.
- **P90/P10 ratio:** the payment index at the 90th percentile divided by the one at the 10th percentile, the same decile ratio the OECD uses for income inequality. It shows how far apart high- and low-paid hospitals are.
- **Wage index:** Medicare's adjustment for local labor costs.
- **Teaching (resident-to-bed ratio):** drives the indirect medical education (IME) add-on.
- **DSH patient percentage:** CMS's Disproportionate Share Hospital Patient Percentage, based on Medicaid and Medicare SSI patient days. It drives disproportionate share hospital (DSH) payments for hospitals serving many low-income patients.
- **Before model:** hospital traits only (star rating, ownership, urban or rural, region).
- **After model:** the before model plus wage index, teaching, and DSH percentage.
- **Threshold:** a hospital is "left over" if its after-model residual (the log of its actual payment index minus the log of its predicted value) is above Q3 + 3 × IQR of all residuals. This is the upper outer fence of Tukey's boxplot rule, beyond which a value is called an extreme outlier [NIST]. On this data it works out to more than 49% above predicted, since a residual r means exp(r) − 1 above predicted.

## 4. How the work was done

**Worked example of the payment index.** Overlake Medical Center (CCN 500051) had 23 Medicare discharges in DRG 470 (hip and knee replacement), with an average total payment of $15,766. Its actual total for the DRG is 23 × $15,766 = $362,621. The national median for DRG 470 is $15,568, so its expected payment is 23 × $15,568, and the ratio for this DRG alone is 1.013. Summed over all 65 of its DRGs, actual payments of $28.83M against expected payments of $28.56M give a payment index of 1.009: Overlake is paid about 1% above the typical price for its mix of patients. Comparing average payment per patient would mislead. Two hospitals both paid $20,000 per patient look the same, but if one treats mostly heart surgery (typical price $30,000) its index is 0.67, and if the other treats mostly pneumonia (typical price $10,000) its index is 2.0 (illustration). Comparing each DRG with its own benchmark removes this case-mix effect, and using the median across hospitals as the benchmark keeps a few very expensive hospitals from pulling it up.

**Pipeline.** Data preparation was done in Databricks as a medallion lakehouse.

| Layer | What it holds | Checks |
|---|---|---|
| Bronze | The CMS file as published, every column read as text: 145,879 rows × 15 columns, 2,906 hospitals, 540 DRGs | 0 corrupt records |
| Silver | Typed and cleaned rows; averages turned into totals (average × discharges), Maryland flagged, nothing deleted | 32 of 32 checks matched an independent pandas calculation |
| Gold | Star schema: hospital dimension (2,906), DRG dimension (540), fact table (145,879), and benchmarks for 539 DRGs | Joins on codes, not names |

The CMS file reports per-patient averages for each hospital and DRG, suppresses pairs with 10 or fewer discharges, and covers Original Medicare fee-for-service stays only. Two further files were joined on the CCN: Hospital General Information matches 2,899 of the 2,906 hospitals, and the FY 2024 Impact File matches 2,891 (the 15 unmatched are newly opened hospitals).

Twenty-eight data-quality issues were found and logged (DQ-1 to DQ-28). The rule throughout was to keep the data and flag the problem. The main decisions were:

- Totals over totals: every ratio is a sum of totals divided once, never an average of averages (DQ-04).
- Codes stay as text so leading zeros survive (DQ-02), and joins use the CCN because 40 hospital names belong to two or more hospitals (DQ-07).
- Maryland rows (3,531 rows, 44 hospitals) are kept but flagged and left out of benchmarks and the index (DQ-13). Of the 223 rows where charges were below payments, 61 are in Maryland.
- DRG 950 is reported only by Maryland hospitals, so it has no benchmark (DQ-22); the 229 DRGs reported by fewer than 30 hospitals are flagged but used.
- The 2024 Hospital General Information snapshot was used instead of the 2026 file because it sits inside the claims year and matches more hospitals (2,899 against 2,867, DQ-24).

**Week 4 thresholds.** The Q3 + 3 × IQR threshold was first used at the cell level. For DRG 470, the median payment is $15,568 (Q1 $13,970, Q3 $18,092), so the threshold is about $30,460, and 7 of 1,187 hospitals are above it. The 3 × IQR multiplier was chosen over the usual 1.5 × IQR because 1.5 × IQR flagged 7,572 hospital and DRG cells against 2,358 at 3 × IQR, too many to review.

**Statistics.** Medians, shares, and percentile bootstrap 95% confidence intervals (5,000 resamples) were calculated for each of the four hypotheses in the proposal. Because the payment index is skewed, groups were compared with rank-based tests (Kruskal-Wallis and Mann-Whitney U), and associations were measured with Spearman's rank correlation (ρ), which measures monotonic association. The between-state share is eta-squared (η²): the between-state sum of squares of log(payment index) divided by its total sum of squares.

**Before and after models.** Both models are ordinary least squares (OLS) regressions of log(payment index) with HC3 heteroskedasticity-consistent (robust) standard errors [MacKinnon and White 1985; Long and Ervin 2000]. Coefficients are reported as percentage differences, exp(b) − 1. Comparing them shows whether a group's gap survives once Medicare's designed adjustments are counted. If a gap shrinks toward zero, Medicare's rules explain it; if it stays, something beyond those rules is at work. All variance inflation factors were between about 1.1 and 1.25, and a weighted least squares (WLS) version weighted by number of discharges gave an R² of 0.81.

**Left-over hospitals and clusters.** Hospitals far above the after-model prediction were flagged with the threshold above. Separately, k-means clustering on the standardized wage index, teaching, and DSH values grouped hospitals into Typical, High-wage, and Teaching profiles; k = 3 had the highest average silhouette width (silhouette score) [Rousseeuw 1987].

## 5. Results

### 5.1 First findings (Week 4)

Before any explanation was tested, the payment index ranged by state from 0.843 in Arkansas to 1.449 in New York (Alaska and California 1.427, Mississippi 0.853). The national index, total actual payments over total expected, was 1.104, while the median hospital was at 0.989. The national figure is higher because the benchmark is a plain median and payments are right-skewed: most hospitals are paid slightly below the benchmark, while a minority of large academic and safety-net hospitals paid well above it lift the volume-weighted total.

At the hospital level, Q1 of the index was 0.889 and Q3 1.140 (IQR 0.251), so the threshold was 1.891, and 51 of the 2,493 hospitals (2.0%) were above it, almost all of them public safety-net systems. In dollars, $8.57B, or 9.75% of non-Maryland total payments ($87.8B), was paid above the state median for each DRG. This is payment variation, not savings, because much of it reflects adjustments Medicare makes on purpose (DQ-23). Urban hospitals were paid 41% more per patient than rural ones in raw terms ($18,651 against $13,199), but only 11% more once case mix was adjusted (payment-weighted index 1.111 against 1.001).

### 5.2 The gap

The typical hospital is paid close to the benchmark. The median payment index was 0.988 (95% CI 0.978 to 0.995), and 47.1% of hospitals were above 1.0 (95% CI 45.1% to 49.0%). The mean is higher, 1.064 (95% CI 1.051 to 1.079), because of the long right tail; Q1 is 0.889 and Q3 1.140. There is nevertheless considerable variation, with a P90/P10 ratio of 1.65 and a maximum of 9.95 (Harris Health). Differences between states account for 39.1% (η², 95% CI 35.3% to 44.5%) of the variance in log(payment index), and the remainder (60.9%) lies within states. A Kruskal-Wallis test across 50 states gives H = 1,075.1 (p < 0.001). The lowest state medians are Vermont 0.80 (6 hospitals), Arkansas 0.83 (34), Louisiana 0.83 (47), Alabama 0.86 (46) and Iowa 0.87 (27); the highest are Alaska 1.67 (7), Wyoming 1.45 (8), Hawaii 1.44 (11), DC 1.39 (6) and California 1.28 (242).

### 5.3 Hypothesis tests

| Hypothesis (proposal wording) | Result |
|---|---|
| H1: Cost varies more by hospital than by region or severity | Supported. η² = 39.1% between states (95% CI 35.3% to 44.5%); 60.9% within states |
| H2: Higher-cost hospitals do not have higher quality ratings | Supported. Medians 0.94 to 1.03 by rating; Spearman ρ = −0.077 (95% CI −0.117 to −0.037) |
| H3: For-profit hospitals show higher charge-to-payment markups | Supported. Median markup 6.6× for-profit, 4.0× non-profit, 3.3× government |
| H4: Rural and urban hospitals differ in cost for the same procedure | Mixed. Medians 0.99 urban and 0.98 rural (Mann-Whitney p = 0.06); mean ratio 1.057 |

**H2, star rating and ownership.** Median payment index by rating, with 95% CIs: 1 star 1.030 (0.994 to 1.081, n = 237), 2 stars 1.012 (0.995 to 1.032, n = 490), 3 stars 0.986 (0.976 to 1.002, n = 698), 4 stars 0.957 (0.945 to 0.969, n = 646), 5 stars 1.001 (0.972 to 1.033, n = 293), unrated 0.944 (0.910 to 1.001, n = 128). A Kruskal-Wallis test says the groups are not identical (H = 38.4, p < 0.001), but the Spearman correlation between rating and index over 2,364 rated hospitals is only −0.077 (p < 0.001), a very weak association with no steady trend. Ownership shows clearer differences: for-profit 0.940 (0.921 to 0.956, n = 494), non-profit 0.991 (0.982 to 1.002, n = 1,679), government 1.029 (1.006 to 1.065, n = 319); H = 59.3, p < 0.001.

**H3, markup.** The median markup ratio is 4.19 (95% CI 4.10 to 4.27; mean 4.83, Q1 3.10, Q3 5.72, range 0.31 to 22.68). By ownership the medians are 6.61 for-profit (5.94 to 7.10), 4.02 non-profit (3.93 to 4.10) and 3.33 government (3.10 to 3.51); H = 357.3, p < 0.001. For-profit hospitals bill the most and are paid the least for their mix of patients, which fits the IPPS: Medicare pays a fixed DRG rate plus its own adjustments, so list prices do not raise what it pays. Three hospitals have a markup below 1 (DQ-27).

**H4, urban and rural.** The urban premium shrinks as each bias is removed: 41% in raw payment per patient, 11% in the payment-weighted index, and 5.7% when each hospital counts once (mean ratio 1.057, 95% CI 1.032 to 1.082). For the typical hospital there is no clear difference: medians 0.990 urban (0.978 to 1.000) and 0.983 rural (0.966 to 0.994), Mann-Whitney U = 581,013, p = 0.06. The mean differs because a small group of urban hospitals sits far above the rest, up to 9.95.

### 5.4 What moves with it

The payment index increases with each of Medicare's three adjustment factors, with Spearman rank correlations (ρ) of 0.60 (95% CI 0.58 to 0.63), 0.43 (0.39 to 0.46), and 0.42 (0.39 to 0.46) for wage index, teaching, and DSH percentage respectively, over 2,489 hospitals. In contrast, it decreases with the markup ratio (ρ = −0.15, 95% CI −0.19 to −0.11). The teaching ratio is 0 for 1,341 of the 2,489 hospitals. Differences by star rating and ownership are less marked: medians range from 0.94 to 1.03 by rating, and government hospitals have a median of 1.03 compared with 0.99 for non-profit and 0.94 for for-profit hospitals.

### 5.5 How much is by design

Including the three factors raises R² from 0.267 to 0.694 and reduces the P90/P10 ratio of the actual-to-predicted payment index to 1.28. The gaps for several groups shrink or reverse once the factors are counted:

| Group (reference) | Before (95% CI) | After (95% CI) |
|---|---|---|
| 1 star (3 stars) | +7.2% (+3.5 to +11.0) | −0.1% (−2.2 to +1.9) |
| 2 stars (3 stars) | +2.1% (−0.4 to +4.5) | +0.6% (−1.0 to +2.2) |
| 4 stars (3 stars) | −2.9% (−4.8 to −1.0) | +0.5% (−0.7 to +1.8) |
| 5 stars (3 stars) | −0.5% (−3.0 to +2.1) | +1.7% (+0.1 to +3.4) |
| Unrated (3 stars) | −3.8% (−7.4 to 0.0) | +1.7% (not significant) |
| For-profit (non-profit) | −5.4% (−7.0 to −3.7) | −3.4% (−4.5 to −2.3) |
| Government (non-profit) | +11.7% (+7.7 to +15.8) | +5.4% (+3.1 to +7.8) |
| Rural (urban) | −0.9% (−2.6 to +0.9) | +8.5% (+7.1 to +10.0) |
| Midwest (South) | +4.0% (+2.1 to +5.9) | −1.0% (−2.3 to +0.3) |
| Northeast (South) | +19.9% (+16.8 to +23.1) | −3.5% (−5.4 to −1.5) |
| West (South) | +29.4% (+26.4 to +32.4) | 0.0% (−2.2 to +2.3) |
| R² | 0.267 (adjusted 0.263) | 0.694 (adjusted 0.692) |

In the after model, a 0.1 rise in the wage index goes with a 5.6% higher payment index (95% CI 5.1% to 6.0%), a 0.1 rise in the resident-to-bed ratio with 5.8% (5.2% to 6.3%), and a 10-point rise in the DSH patient percentage with 2.2% (1.7% to 2.8%).

Thus, the regional and star-rating gaps can be accounted for by the three factors. The government premium is reduced by about half, but it is still present. The rural result moves the other way: after allowing for the wage index, rural hospitals are paid about 8.5% more than urban hospitals with the same factors.

These analyses parallel published work on Medicare variation, which reports how much the spread shrinks once prices and special payments are removed. For example, MedPAC's 2011 report found that the 90th-to-10th percentile ratio of spending falls from about 1.55 to 1.44 once differences in prices and special payments are removed, and to 1.30 once health status is also adjusted for, with prices and special payments explaining about 17% of spending variation [MedPAC 2011]. Similarly, Gottlieb and colleagues found that price adjustment lowers regional variation, but not by much [Gottlieb et al. 2010]. Those studies work by region rather than at the hospital level, so the numbers cannot be compared directly, but the before-and-after logic is the same.

### 5.6 Model checks

The after-model residuals are centered on zero, with a wider spread at high predicted values and a long right tail on the Q-Q plot; that tail is the small group of hospitals paid far above prediction (Section 6). The uneven spread is why HC3 standard errors are used. Variance inflation factors are 1.12 (wage index), 1.13 (teaching) and 1.25 (DSH), far below the commonly used cutoffs of 5 or 10 [SSCC], so the three factors are not measuring the same thing. In the discharge-weighted WLS version, where large hospitals count more, the factor effects barely change and the for-profit gap holds, while the government and rural premiums roughly halve:

| Estimate | OLS | WLS (weighted by discharges) |
|---|---|---|
| Wage index +0.1 | +5.6% | +5.2% |
| Resident-to-bed +0.1 | +5.8% | +5.3% |
| DSH +10 points | +2.2% | +2.7% |
| For-profit | −3.4% | −3.1% |
| Government | +5.4% | +2.8% |
| Rural | +8.5% | +3.9% |
| Northeast / Midwest / West | −3.5% / −1.0% / 0.0% | −3.7% / −2.1% / −2.1% |
| R² | 0.694 | 0.812 |

The government and rural premiums therefore come mostly from smaller hospitals.

### 5.7 The rural premium

The rural +8.5% is consistent with Medicare's special payment programs for rural hospitals. In the Impact File, 61% of rural hospitals in the frame are Sole Community Hospitals or Medicare-Dependent Hospitals, compared with only 5% of urban hospitals. Rural hospitals with one of these designations have a median payment index of 1.02, compared with 0.92 for other rural hospitals. A Sole Community Hospital is paid the higher of the standard prospective payment rate or a rate based on its own historical costs, and a Medicare-Dependent Hospital receives a blend weighted toward its historical costs [MedPAC Payment Basics, CAH 2024]. Neither designation is a factor in the after model, so this is a likely explanation rather than a tested one.

## 6. The 27 left-over hospitals

The threshold flags 27 of the 2,476 hospitals (residual Q1 −0.069, Q3 0.048, threshold 0.397 on the log scale, or 49% above predicted). Compared with the 51 Week 4 outliers, 28 are no longer flagged once the wage index, teaching and DSH are counted, 23 are still flagged, and 4 are new. Of the 27, 14 are non-profit, 12 government and 1 for-profit; 20 are urban and 7 rural. The largest gaps are Harris Health (index 9.95 against 1.66 predicted, +499%, 254 discharges), Stroger (5.17 against 1.82, +184%), Queens (3.74 against 1.61, +132%), JPS (2.97 against 1.31, +126%), Parkland (3.76 against 1.70, +121%), Woodhull (3.92 against 1.80, +118%), Los Banos (+106%), Vail (+104%), Los Alamos (+96%) and Kings County (4.17 against 2.18, +91%).

Fields in the FY 2024 Impact File divide the 27 hospitals into three mutually exclusive groups.

### 6.1 Public safety-net hospitals (10)

Harris Health, John H. Stroger Jr., Queens, JPS Health Network, Parkland, Woodhull, Kings County, University Health Truman, Contra Costa Regional, and Elmhurst all have an uncompensated care payment (UCP) per claim amount above $5,000 in the Impact File. There is no single standard definition of a safety-net hospital, and published definitions differ [MedPAC June 2022, Ch. 3]; this study uses the label for these ten public hospitals with large UCP per claim amounts. For Harris Health this is as much as $120,606 per claim, on only 254 fee-for-service discharges in this data.

Since FY 2014, CMS has paid interim uncompensated-care payments on a per-discharge basis through claims processing [HFMA]. CMS divides each hospital's estimated yearly uncompensated-care amount by its average number of fee-for-service stays and adds the result to the payment for each stay. A hospital with few fee-for-service stays therefore receives a much larger add-on per stay [MedPAC June 2026, Ch. 4].

The evidence strongly supports, but does not prove, that these add-ons appear in the payments used here. The CMS technical specification builds total payments from the DRG price, outlier, and pass-through amounts, and ResDAC defines the DRG price from the claim's Medicare payment amount. No CMS document found states outright that uncompensated-care add-ons are included. After subtracting each hospital's per-claim amount, six of the ten hospitals fall to or below their predicted payment (Harris Health, Stroger, JPS, Parkland, Truman, Elmhurst). Four stay above it even then (Queens +49.5%, Kings County +35.1%, Contra Costa +27.4%, Woodhull +26.0%). The per-claim amounts are CMS estimates for FY 2024 and may not match the claim period exactly.

Note on DQ-28: Queens Hospital Center is coded as non-profit in the Hospital General Information file. However, NYC's 311 service lists it among the city's 11 public hospitals [NYC 311]. The data were left as coded and the discrepancy is footnoted.

### 6.2 Sole Community and remote hospitals (10)

Memorial Hospital Los Banos, Vail Health, Los Alamos Medical Center, Fairbanks Memorial, Bartlett Regional, Central Peninsula General, St. John's Medical Center, Maui Memorial, Flagstaff Medical Center, and Kona Community. All ten are Sole Community Hospitals in the Impact File (provider type 16 or 17). As noted in 5.7, they can be paid on their own historical costs when those are higher than the standard rate [MedPAC Payment Basics, CAH 2024]. Five of them are in Alaska or Hawaii, where CMS also applies a cost-of-living adjustment to the non-labor share of the payment [CMS Acute Inpatient PPS]; the Impact File lists factors of 1.22 to 1.25 for these five.

### 6.3 Kaiser hospitals in California (7)

San Francisco, Santa Clara, Downey, Roseville, Manteca, South San Francisco, and Walnut Creek. All 23 Kaiser hospitals in the frame are paid above their prediction (median +39.6%), and seven cross the threshold. Medicare is a small part of their inpatient business: the Impact File's Medicare percentage (Medicare days as a percent of total inpatient days) is only 2% to 4%. California's HCAI hospital profiles show the same pattern; for example, at Kaiser South San Francisco, Medicare fee-for-service is 4.5% of inpatient revenue, compared with 62.7% for Medicare managed care [HCAI facility profile]. Kaiser accounts for about half of California's commercial and Medicare Advantage utilization [HCAI 2023 brief]. These hospitals also have a much higher estimated operating outlier payment share (the Impact File's OUTFACT_F, estimated operating outlier payments as a share of federal operating IPPS payments): a median of 0.15, compared with 0.019 for all hospitals in the frame.

No published source found explains why Kaiser's few traditional Medicare stays are paid so far above prediction. For now, the pattern is recorded and its cause is left as an open question for future work.

## 7. Hospital clusters

K-means on the standardized wage index, teaching ratio and DSH percentage, with k = 3 chosen by the highest average silhouette width (k = 2: 0.511, k = 3: 0.519, k = 4: 0.289, k = 5: 0.322, k = 6: 0.318), gives three descriptive groups. The clusters are not in the regressions.

| Cluster | Hospitals | Median wage index | Median resident-to-bed | Median DSH share | Median payment index | Week 4 outliers | Left over (27) | Urban / rural | Non-profit / for-profit / government |
|---|---|---|---|---|---|---|---|---|---|
| Typical | 1,886 | 0.933 | 0 | 0.26 | 0.939 | 3 | 7 | 1,350 / 536 | 1,275 / 384 / 227 |
| High-wage | 346 | 1.519 | 0 | 0.40 | 1.246 | 19 | 11 | 308 / 38 | 231 / 80 / 35 |
| Teaching | 244 | 1.033 | 0.544 | 0.42 | 1.343 | 29 | 9 | 236 / 8 | 163 / 28 / 53 |

48 of the 51 Week 4 outliers fall in the high-wage and teaching clusters, which hold only 590 of the 2,476 hospitals.

## 8. Limitations

- Payments are not costs. A high payment index is not evidence of waste.
- The after model leaves out Sole Community, Medicare-Dependent, cost-of-living, outlier, and uncompensated-care payments. These are likely behind much of what remains.
- The Impact File factors are CMS estimates for FY 2024 and may differ from the factors applied to each claim.
- Hospitals with few DRGs or few fee-for-service stays have noisier indexes.
- Ownership comes from Hospital General Information as coded (see DQ-28).

## 9. Deliverables

- Tableau Public workbook: "CMS Medicare Payment Gap (IMT 600)", with two stories built on the same sheets: Walkthrough (8 story points) and Complete edition (11 story points).
- GitHub repository: cms-medicare-cost-variation (notebooks 01 to 06, data-quality log, README).
- Final slide deck: "CMS Medicare Payment Gap: Final Results" (29 slides), in the repository as reports/final_deck.pdf.
- Databricks: Gold tables and exports in /Volumes/workspace/cms/exports/.
- Working files: the research list with groups and sources, the Tableau data files, and the KPI card, saved in the IMT 600 Drive folder.

## Sources

- CMS. Medicare Fee-For-Service Provider Utilization & Payment Data, Inpatient: Technical Specifications and Methodology (project files).
- CMS. FY 2024 IPPS Final Rule Impact File and variable descriptions (project files).
- CMS. Medicare Inpatient Hospitals by Provider and Service: Data Dictionary (May 2023) (project files).
- NIST/SEMATECH. e-Handbook of Statistical Methods, 7.1.6 What are outliers in the data? https://itl.nist.gov/div898/handbook/prc/section1/prc16.htm
- MacKinnon JG, White H. Some heteroskedasticity-consistent covariance matrix estimators with improved finite sample properties. Journal of Econometrics 29(3), 1985.
- Long JS, Ervin LH. Using heteroscedasticity consistent standard errors in the linear regression model. The American Statistician 54(3), 2000. https://jslsoc.sitehost.iu.edu/files_research/testing_tests/hccm/99TAS.pdf
- Rousseeuw PJ. Silhouettes: a graphical aid to the interpretation and validation of cluster analysis. Journal of Computational and Applied Mathematics 20, 1987.
- MedPAC. June 2022 Report to the Congress, Chapter 3: Supporting safety-net providers. https://www.medpac.gov/wp-content/uploads/2022/06/Jun22_Ch3_MedPAC_Report_to_Congress_SEC.pdf
- CMS. Maryland Total Cost of Care Model. https://www.cms.gov/priorities/innovation/innovation-models/md-tccm
- OECD. Income inequality (P90/P10 definition). https://data.oecd.org/inequality/income-inequality.htm
- CMS. Acute Inpatient PPS. https://cms.gov/medicare/payment/prospective-payment-systems/acute-inpatient-pps
- HFMA. FY14 IPPS changes related to DSH uncompensated care payments. https://www.hfma.org/payment-reimbursement-and-managed-care/medicare-payment-and-reimbursement/20451/
- MedPAC. June 2026 Report to the Congress, Chapter 4: Estimated association between Medicare Advantage enrollment and hospitals' and post-acute care providers' finances. https://www.medpac.gov/wp-content/uploads/2026/06/Jun26_Ch4_MedPAC_Report_To_Congress_SEC.pdf
- MedPAC. Payment Basics: Critical Access Hospitals Payment System (October 2024). https://www.medpac.gov/wp-content/uploads/2024/10/MedPAC_Payment_Basics_24_CAH_FINAL_SEC.pdf
- MedPAC. Regional Variation in Medicare Service Use (January 2011). https://www.medpac.gov/wp-content/uploads/import_data/scrape_files/docs/default-source/reports/Jan11_RegionalVariation_report.pdf
- Gottlieb DJ, Zhou W, Song Y, Andrews KG, Skinner JS, Sutherland JM. Prices Don't Drive Regional Medicare Spending Variations. Health Affairs 29(3), 2010. https://pmc.ncbi.nlm.nih.gov/articles/PMC2919810
- ResDAC. DRG Price Amount. https://resdac.org/cms-data/variables/drg-price-amount
- HCAI. Payment Arrangements in California's Commercial and Medicare Advantage Markets. https://hcai.ca.gov/visualizations/payment-arrangements-in-californias-commercial-and-medicare-advantage-markets
- HCAI. Kaiser Foundation Hospital, South San Francisco, hospital profile. https://hcai.ca.gov/facility/kaiser-foundation-hospital-south-san-francisco/
- NYC 311. Public hospitals. https://portal.311.nyc.gov/article/?kanumber=KA-02793
- SSCC, University of Wisconsin-Madison. Regression Diagnostics with Stata, 7: No Multicollinearity. https://www.sscc.wisc.edu/sscc/pubs/RegDiag-Stata/no-multicollinearity.html
