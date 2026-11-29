# Slide 14 — Product-Page Visits: Original Histogram

**Phase:** 03 — Exploratory Data Analysis  
**Status:** Draft for scientific and editorial review  
**Presentation type:** Research progress report

## Full preparation notes (not displayed or read aloud)

Research question: What is the shape of the ProductRelated distribution for purchasing and non-purchasing sessions?

In the documented Lesson 9 experiment, the original Matplotlib figure was generated from the two groups of sessions selected by Revenue. The code uses two separate calls to hist with bins=40, a steelblue no-purchase panel and a darkorange purchase panel. Both vertical axes represent the number of sessions, not percentages. The saved research output is the existing repository file figures/product_pages_histogram.png; this slide reuses it unchanged.

Lesson 9 records that both distributions are strongly right-skewed, with most observations concentrated at relatively low product-page counts and long right tails. This is consistent with the mean exceeding the median in both groups, as shown on Slide 12. High counts are potential extremes, not automatically errors.

| Supporting observation | No purchase | Purchase |
|---|---:|---:|
| Sessions | 10,422 | 1,908 |
| Mean | 28.71 | 48.21 |
| Median | 16 | 29 |
| Minimum | 0 | 0 |
| Maximum | 705 | 534 |

There are two main obstacles to direct comparison of bar heights: unequal group sizes and independently determined bins. Both panels use 40 bins, but the recorded ranges differ, so the bin widths differ. From the documented ranges and the default equal-width bin construction, the widths are approximately 17.625 and 13.35 visits, respectively. Equal bin counts do not mean equal bin boundaries. The panels also use independently scaled axes, so apparent heights on the page must not be treated as comparable rates. A common set of bin boundaries and within-group percentages makes the comparison more interpretable, as implemented in Lesson 10.

This is full-dataset descriptive exploration, including the eventual test partition. The histogram is not model performance, does not establish causal effects, and does not establish early-session feature availability. PageValues leakage remains unresolved. No new experiment, outlier removal or regenerated histogram is introduced here.

## Visible slide content

### Visualizing the Distribution of Product-Page Visits

![Original Python-generated two-panel histogram of product-page visits by purchase outcome](../../../figures/product_pages_histogram.png)

**Both groups show long right tails.**

**Comparison limitation:** Unequal sample sizes · Different bin widths

*Source: original Lesson 9 Python experiment.*

## Speaker notes — delivery script

After examining selected percentiles, I visualized the full distribution of product-page visits using two histograms.

The left panel represents sessions without a purchase, and the right panel represents purchasing sessions. Both distributions are strongly right-skewed, with many sessions concentrated at lower page counts and relatively few observations extending into long right tails.

This supports our earlier observation that the means are higher than the medians.

However, there is an important limitation. The vertical axes show raw session counts, and the non-purchase group is much larger. Although both histograms use forty bins, their bin boundaries are different.

**Transition to Slide 15:** To make the comparison more meaningful, I used shared bin boundaries and converted the counts into percentages within each group.

### Delivery cues

- Begin with the original figure, not the supporting statistics table.
- Point to the concentration of observations at low counts and then the right tails.
- Point to the vertical axes and explain why raw counts cannot be interpreted as relative frequencies across groups.
- Do not estimate exact bin frequencies or claim the shape establishes causation.
- Estimated delivery: 60–80 seconds including pauses and transition; confirm through personal rehearsal.

### Possible professor questions

| Question | Answer |
|---|---|
| What does right skew mean here? | The distribution has a long tail toward higher product-page counts. |
| Why use a histogram instead of just the mean? | It shows frequency across intervals and reveals shape and tails that central summaries cannot describe fully. |
| Why are the panels not directly comparable as rates? | They use raw counts from unequal group sizes and different bin boundaries. |
| Both use 40 bins. Why are widths different? | Equal numbers of bins are computed over different data ranges; the intervals therefore differ. |
| Are the large values errors? | Not necessarily; the figure alone does not establish invalid observations. |
| How did you address comparability? | The next experiment uses shared ten-visit bins and each outcome group's own denominator to express percentages. |

## Visual instructions

- Embed the original research PNG directly from the repository root figures directory. Preserve both panels, original colors, axes and titles.
- Place the original chart on a white slide with the established navy title and restrained takeaway text. Do not recolor the empirical chart or replace it with an invented SVG.
- Use the chart at full available slide width; keep explanatory text minimal.
- Do not claim a fresh pixel-level inspection: the repository tree confirms the original PNG exists, but current connector attempts to read the binary image failed. Shape observations are grounded in the documented Lesson 9 review and code. Verify the actual display of the PNG before projection.

## Source references

- [Lesson 9 — Original histograms](../../../docs/02_dataset_exploration/07_histogram_product_pages.md)
- [Lesson 7 — Summary statistics](../../../docs/02_dataset_exploration/05_mean_median_outliers.md)
- [Lesson 10 — Normalized histograms](../../../docs/02_dataset_exploration/08_normalized_histograms.md)
- [Original Python figure](../../../figures/product_pages_histogram.png)
- [Exploration implementation](../../../src/01_explore_dataset.py)
- [Slide 13](Slide_13_Percentiles_and_IQR.md)
- [Phase 03 narrative](../Phase_03_Exploratory_Data_Analysis_Narrative.md)
