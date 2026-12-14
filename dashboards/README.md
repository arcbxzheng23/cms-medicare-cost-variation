# How to read the CMS Medicare payment gap dashboards

Tableau Public workbook: "CMS Medicare Payment Gap (IMT 600)", by ben.cheng1247 (path CMSMedicarePaymentGapIMT600). The workbook holds two stories built on the same sheets. The Walkthrough has eight story points and tells the argument in the order used for the final walk-through. The Complete edition has eleven story points and shows every result behind the project, including the within-state spread, the cluster profiles and the safety-net check. Both open on the headline numbers.

- Walkthrough: https://public.tableau.com/app/profile/ben.cheng1247/viz/CMSMedicarePaymentGapIMT600/WalkthroughwhatexplainsMedicaresinpatientpaymentgapandhowmuchisbydesign
- Complete edition: https://public.tableau.com/views/CMSMedicarePaymentGapIMT600/CompleteeditioneveryresultbehindMedicaresinpatientpaymentgap

## The measure behind every chart

The payment index is a hospital's actual total payments for its Medicare inpatient stays divided by its expected payment: what it would have been paid at the national median payment for each of its DRGs. Total payments are CMS's Average Total Payments times discharges, which include Medicare's payment, the patient's deductible and coinsurance, and any third-party payments. Thus 1.0 means the hospital is paid like the typical hospital for the same mix of stays, and 1.30 means it is paid 30% more. There are 2,493 hospitals in the frame (Maryland excluded, at least 5 DRGs), and the 2,476 with complete factors are used in the models and in every chart below (see the note on the scatter at the end).

The before model explains the log payment index with the hospital's own traits (ownership, region, star rating, urban or rural). The after model adds Medicare's own adjustment factors: wage index, teaching intensity (resident-to-bed ratio) and DSH patient percentage. "Actual vs predicted" is the payment index divided by the after model's prediction, so 1.0 means a hospital is paid exactly what Medicare's adjustments predict.

## Which story points appear in which story

| Sheet | Walkthrough | Complete edition |
|---|---|---|
| Headline numbers | 0 | 0 |
| How payment index is spread across hospitals | 1 | 1 |
| Median payment index by state (equal-size tiles) | 2 | 2 |
| Within-state spread: every hospital by state | | 3 |
| Payment index vs Medicare's adjustment factors | 3 | 4 |
| Cluster profiles: size and medians of each factor | | 5 |
| Group gaps shrink once Medicare's adjustments are counted (dumbbell) | 4 | 6 |
| Spread after Medicare's adjustments (actual vs predicted) | 5 | 7 |
| Where the 27 come from: every hospital vs its prediction | 6 | 8 |
| 27 hospitals still far above prediction, by likely reason | 7 | 9 |
| Safety-net hospitals before and after removing the UCP add-on | | 10 |

## Reading each chart, and why that chart type was chosen

### Headline numbers (text summary)

What it shows: three numbers that carry the whole result. Hospitals still far above prediction: 27. Variation explained (R-squared): 0.27 before, 0.69 after. Payment spread (P90/P10): 1.65 before, 1.28 after. The 27 and both P90/P10 values are computed live in Tableau from the hospital data; the R-squared values come from the regression output.

Why this type: these three were chosen because MedPAC, KFF, and Gottlieb and colleagues all report the spread before and after adjustment, and Tableau's own guidance recommends a few big numbers that give context to the charts. Opening on them tells the viewer what to look for before any chart appears.

### 1. How payment index is spread across hospitals (histogram)

How to read it: each bar counts the hospitals whose payment index falls in a 0.05-wide bin; the last bar collects everything at 3.0 and above. The three vertical lines mark P10 (0.8215), the median (0.9883) and P90 (1.352). The long right tail is the gap: a hospital at P90 is paid 1.65 times as much as one at P10 for the same mix of stays.

Why this type: the question is how one measure is distributed across 2,476 hospitals, which the Financial Times Visual Vocabulary files under "distribution" and for which it calls the histogram the standard choice, with small gaps between columns so the shape stands out. A histogram shows the skew and the tail directly, which a single summary number cannot.

### 2. Median payment index by state (equal-size tile map)

How to read it: each square is one state, placed on the standard hex-map grid so neighbors stay roughly in place. Color is the median payment index of that state's hospitals on a diverging scale centered at 1.0: orange is above the national benchmark, blue is below, and near white is about 1.0. Alaska (1.67) is the darkest tile; DC, Hawaii, Wyoming, California, Oregon, New York and Connecticut are also clearly orange.

Why this type: a regular choropleth gives each state an area set by its land size, so Alaska and Texas dominate and small Northeastern states such as Delaware and Rhode Island are hard to see. Tableau's guidance on hex-tile maps presents them as a way to remove this "Alaska effect" by giving every state the same size, at the cost of geographic precision, which this chart does not need. Tableau Public's web editor has no custom hexagon shape, so the tiles are squares laid out on Matt Chambers' hex-map grid; equal-size square tile grid maps are the same idea, which Tableau also documents.

### 3. Within-state spread: every hospital by state (strip plot, Complete edition only)

How to read it: each row is a state and each dot is one hospital, on a log scale; the short vertical line is the state median, and states are sorted from highest median to lowest. Rows overlap heavily: most states have hospitals well below and well above 1.0. This is why state explains only 39% of the variance in log(payment index) (eta-squared, η²) and 61% lies within states.

Why this type: the point is that state medians hide most of the spread. Plotting every hospital as a position on one shared axis lets the viewer compare spreads across states directly, and Cleveland and McGill's graphical perception experiments found position along a common scale to be the most accurately read encoding. The log scale keeps the few extreme hospitals (one Texas hospital near 10) from squeezing everyone else into one corner.

### 4. Payment index vs Medicare's adjustment factors (scatter plot with a switchable x-axis)

How to read it: one dot per hospital, payment index on a log-scaled y-axis with a reference line at 1.0. The "Factor on x-axis" control switches between wage index, teaching (resident-to-bed ratio) and DSH patient percentage. Dots are colored by k-means cluster: Typical (gray), High-wage (teal) and Teaching (red). The upward drift in each view matches the Spearman rank correlations (ρ): 0.60 for wage index, 0.43 for teaching and 0.42 for DSH.

Why this type: the question is whether two continuous measures move together, which is the "correlation" family in the FT Visual Vocabulary; Tableau's chart guide also recommends scatter plots for relationships between two measures and notes they can be enhanced with cluster analysis. One switchable scatter keeps all three factors on the same y-axis instead of spreading them across three charts.

### 5. Cluster profiles: size and medians of each factor (bar charts, Complete edition only)

How to read it: one row per cluster and one panel per measure: hospital count, then the median wage index, teaching ratio, DSH percentage and payment index. Typical: 1,886 hospitals, median payment index 0.9386. High-wage: 346 hospitals, median wage index 1.5189, median payment index 1.2455. Teaching: 244 hospitals, median teaching ratio 0.5442, median payment index 1.3430.

Why this type: these are comparisons of a value across three categories, which Tableau's chart guide assigns to bar charts. The scales necessarily differ between panels because the measures have different units; however, all bars within each panel extend from a common zero baseline, so lengths compare fairly. The colors match the scatter so the viewer can carry the clusters from one chart to the next.

### 6. Group gaps shrink once Medicare's adjustments are counted (dumbbell chart)

How to read it: each row is a hospital group, measured as the % payment gap against its reference group for the same mix of stays. The gray dot is the before model and the blue dot is the after model; the line between them is the change. West falls from +29.4% to 0.0%, Northeast from +19.9% to -3.5%, government hospitals from +11.7% to +5.4%, and 1-star hospitals from +7.2% to -0.1%. Rural moves the other way, from -0.9% to +8.5%, which the report discusses. A gap that moves to zero is explained by Medicare's own adjustments; one that stays is not. The 95% confidence interval for each after estimate is in the report and the original grouped bar sheet.

Why this type: the question is how much each gap changes between two states, before and after. Tableau describes dumbbell charts as a way to show the change between two data points, and dumbbell guides from DataCamp and The Data School recommend them over side-by-side bars when the gap between two values across many categories is the message, because the reader looks at one line instead of comparing pairs of bars. Both dots sit on one common axis, which again uses the most accurate encoding.

### 7. Spread after Medicare's adjustments (histogram of actual vs predicted)

How to read it: the same kind of histogram as point 1, but of the actual-to-predicted payment index. The gray lines mark P10 (0.8926), the median (0.9799) and P90 (1.1392), so P90/P10 falls to 1.28 from 1.65; their rounded values are in the axis title so the labels do not overlap. The bars are blue to match the "after" color used throughout. R-squared rises from 0.267 to 0.694.

Why this type: using the same chart type as point 1 lets the viewer compare the two distributions directly: the after histogram is visibly narrower. Keeping the form identical means any difference the viewer sees comes from the data, not from a change of chart.

### 8. Where the 27 come from: every hospital vs its prediction (residuals vs fitted values plot)

How to read it: each dot is a hospital. The x-axis is the after model's predicted payment index and the y-axis is how far above that prediction it is paid, in %. The horizontal line at 49% is the threshold: Q3 + 3 × IQR of the after-model residuals (log scale), which is the upper outer fence of Tukey's boxplot rule for extreme outliers. Gray dots are the 2,449 hospitals below it; the 27 above it are colored by likely reason: purple for Kaiser hospitals in California, blue for public safety-net hospitals, and green for Sole Community and remote hospitals. The lowest flagged hospital sits at 49.86% and the highest unflagged one at 46.98%, so the cut falls in a natural gap.

Why this type: the standard way to check a regression is to plot residuals against fitted (predicted) values, often called a residuals vs fits plot; Yellowbrick's documentation, for example, describes the residuals plot as a way to see where in the target range a model makes more or less error. This chart shows that the 27 are not a quirk of one prediction range, and it shows how far above the threshold each one sits.

### 9. 27 hospitals still far above prediction, by likely reason (sorted bar chart)

How to read it: one bar per hospital, length equal to % above predicted, sorted within reason group and colored with the same three colors. Hovering shows ownership, the Medicare percentage (Medicare days as a percent of total inpatient days), the cost-of-living adjustment factor, provider type, the uncompensated care payment (UCP) per claim amount, and the estimated operating outlier payment share. The groups are 10 safety-net, 10 Sole Community or remote, and 7 Kaiser. The first two explanations are supported by CMS's Impact File and published sources, whereas the Kaiser pattern has no published explanation and is treated as an open question.

Why this type: the viewer needs to rank named hospitals and read their names, which the FT Visual Vocabulary files under "ranking" with the ordered bar chart as the standard form. Horizontal bars leave room for full hospital names.

### 10. Safety-net hospitals before and after removing the UCP add-on (dot plot, Complete edition only)

How to read it: one row per safety-net hospital. The gray dot is % above predicted as paid; the blue dot is the same measure after subtracting the hospital's uncompensated care payment (UCP) per claim amount. The vertical line at 0 means paid exactly as predicted. Removing the UCP add-on puts 6 of the 10 at or below prediction, which is why the report calls the UCP explanation strongly supported, not proven.

Why this type: like the dumbbell, it compares two values per category on one common axis, and dots keep the chart readable when one hospital (Harris Health) sits far to the right of the others.

## Color and design choices across both stories

Gray always means "before" or "other" and blue always means "after", so the same color carries the same meaning on every sheet. Reason groups keep one color each (Kaiser purple, safety-net blue, Sole Community and remote green) on both the residual plot and the 27-hospital bar chart. The state tiles use a diverging scale centered at 1.0 because the benchmark is a meaningful midpoint, so a hospital or state above it reads as warm and one below it as cool.

## Data files

- tableau_hospitals.csv: one row per hospital, with the payment index, predicted value, actual over predicted, cluster, research group, and Impact File fields (uncompensated-care payment per claim, outlier share, provider type, Medicare day share, cost-of-living factor).
- tableau_before_after.csv: the before and after coefficients with 95% confidence intervals, by variable and level.
- research_list_completed.csv: the 27 left-over hospitals with group, likely reason, source links, and the payment after subtracting uncompensated-care amounts.

## Caveats

The main caveats are that these are payments rather than costs, so a high index is not evidence of waste, and that the Impact File factors are CMS estimates for FY 2024 that may differ from those applied to each claim. In addition, Queens Hospital Center is coded as non-profit in the source data even though NYC lists it as a public hospital (DQ-28); it is left as coded. On the scatter, the 17 hospitals outside the model frame are labelled "Not in models (17)" in the cluster legend; the 13 that have Impact File factors appear as dots and the other 4 do not.

## Chart-choice sources

- Financial Times, Visual Vocabulary (chart types grouped by what the data should show): https://github.com/Financial-Times/chart-doctor/blob/main/visual-vocabulary/README.md and the EU Data Visualisation Guide summary: https://data.europa.eu/apps/data-visualisation-guide/visual-vocabulary
- Cleveland, W. S., and McGill, R. (1984). Graphical perception: theory, experimentation, and application to the development of graphical methods. Journal of the American Statistical Association, 79(387).
- Tableau, "How to use hex-tile maps to eliminate the Alaska effect": https://www.tableau.com/blog/viz-whiz-hex-tile-maps-64713
- Tableau, "How to make tile grid maps in Tableau": https://www.tableau.com/blog/how-make-tile-grid-maps-tableau
- Tableau (Ryan Sleeper), "How to make dumbbell charts in Tableau": https://www.tableau.com/about/blog/2016/10/how-make-dumbbell-charts-tableau-60319
- DataCamp, "How to create dumbbell charts in Tableau": https://www.datacamp.com/tutorial/dumbbell-chart-tableau
- The Data School, "How to create dumbbell charts in Tableau": https://www.thedataschool.co.uk/marcel-wiechmann/how-to-create-dumbbell-charts-in-tableau-a-step-by-step-guide
- Tableau whitepaper, "Which chart or graph is right for you?": https://www.tableau.com/learn/whitepapers/which-chart-or-graph-is-right-for-you
- Penn State STAT 501, 4.2 Residuals vs. Fits Plot: https://online.stat.psu.edu/stat501/book/export/html/912
- NIST/SEMATECH e-Handbook, What are outliers in the data? (inner and outer fences): https://itl.nist.gov/div898/handbook/prc/section1/prc16.htm
- Yellowbrick, Residuals Plot documentation: https://yellowbrick.readthedocs.io/en/v1.5/api/regressor/residuals.html

## Screenshots (Complete edition)

Taken from Tableau Public on 2026-12-12. Each image is one story point; the Walkthrough uses the same sheets.

**0. Headline numbers: 27 hospitals still far above prediction; R² 0.27 before, 0.69 after; P90/P10 1.65 before, 1.28 after**

![0. Headline numbers: 27 hospitals still far above prediction; R² 0.27 before, 0.69 after; P90/P10 1.65 before, 1.28 after](screenshots/complete_00_headline.jpg)

**1. The gap: payment index for 2,476 hospitals; P10 0.82, median 0.99, P90 1.35; P90/P10 = 1.65**

![1. The gap: payment index for 2,476 hospitals; P10 0.82, median 0.99, P90 1.35; P90/P10 = 1.65](screenshots/complete_01_histogram_before.jpg)

**2. By state: median payment index per state on equal-size tiles (Vermont 0.80 lowest, Alaska 1.67 highest)**

![2. By state: median payment index per state on equal-size tiles (Vermont 0.80 lowest, Alaska 1.67 highest)](screenshots/complete_02_tile_map.jpg)

**3. Within states: one dot per hospital (log scale), line = state median; 39% of the variation is between states, 61% within**

![3. Within states: one dot per hospital (log scale), line = state median; 39% of the variation is between states, 61% within](screenshots/complete_03_within_state.jpg)

**4. What moves with the gap: payment index against the wage index (switch to teaching or DSH with the control); Spearman rho 0.60, 0.43, 0.42**

![4. What moves with the gap: payment index against the wage index (switch to teaching or DSH with the control); Spearman rho 0.60, 0.43, 0.42](screenshots/complete_04_factor_scatter.jpg)

**5. Three hospital profiles (k-means): Typical 1,886, High-wage 346, Teaching 244, with median factors and payment index**

![5. Three hospital profiles (k-means): Typical 1,886, High-wage 346, Teaching 244, with median factors and payment index](screenshots/complete_05_clusters.jpg)

**6. Before vs after: each group's gap before (gray) and after (blue) the wage, teaching and DSH adjustments**

![6. Before vs after: each group's gap before (gray) and after (blue) the wage, teaching and DSH adjustments](screenshots/complete_06_dumbbell.jpg)

**7. After adjustment: actual / predicted payment; P10 0.89, median 0.98, P90 1.14; P90/P10 = 1.28**

![7. After adjustment: actual / predicted payment; P10 0.89, median 0.98, P90 1.14; P90/P10 = 1.28](screenshots/complete_07_histogram_after.jpg)

**8. Left over: % above the after model's prediction against the predicted index; threshold 49% (Q3 + 3 x IQR); 27 hospitals above it**

![8. Left over: % above the after model's prediction against the predicted index; threshold 49% (Q3 + 3 x IQR); 27 hospitals above it](screenshots/complete_08_residual_plot.jpg)

**9. The 27 by likely reason: 10 public safety-net, 10 Sole Community / remote, 7 Kaiser in California**

![9. The 27 by likely reason: 10 public safety-net, 10 Sole Community / remote, 7 Kaiser in California](screenshots/complete_09_the_27_bars.jpg)

**10. Safety-net check: % above prediction as paid (gray) and after removing the UCP add-on (blue); 6 of 10 fall to or below prediction**

![10. Safety-net check: % above prediction as paid (gray) and after removing the UCP add-on (blue); 6 of 10 fall to or below prediction](screenshots/complete_10_safety_net_ucp.jpg)

