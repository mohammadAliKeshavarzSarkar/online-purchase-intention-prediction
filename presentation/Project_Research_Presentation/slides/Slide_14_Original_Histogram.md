# Slide 14 — Product-Page Visits: Original Histogram

**Phase:** 03 — Exploratory Data Analysis  
**Status:** Scientific and editorial review completed; original PNG reference verified; ready for rehearsal (visual display check pending)  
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

There are two main obstacles to direct comparison of bar heights: unequal group sizes and independently determined bins. Both panels use 40 bins, but the recorded ranges differ, so the bin widths differ. From the documented ranges and the default equal-width bin construction, the widths are (705 − 0)/40 = 17.625 and (534 − 0)/40 = 13.35 visits, respectively. These are calculated bin widths, not measured bin frequencies. Equal bin counts do not mean equal bin boundaries. The panels also use independently scaled axes, so apparent heights on the page must not be treated as comparable rates. A common set of bin boundaries and within-group percentages makes the comparison more interpretable, as implemented in Lesson 10.

This is full-dataset descriptive exploration, including the eventual test partition. The histogram is not model performance, does not establish causal effects, and does not establish early-session feature availability. PageValues leakage remains unresolved. No new experiment, outlier removal or regenerated histogram is introduced here.

## Visible slide content

### Visualizing the Distribution of Product-Page Visits

![Original Python-generated two-panel histogram of product-page visits by purchase outcome](../../../figures/product_pages_histogram.png)

**Both distributions are right-skewed.**

**Comparison limitations:** Unequal sample sizes (10,422 vs. 1,908) · Different bin widths

*Source: original Lesson 9 Python experiment.*

## Speaker notes — delivery script

To see the shape of the distributions, I plotted these two histograms using the original session counts.

The left panel represents non-purchasing sessions, and the right represents purchasing sessions. Both distributions are right-skewed. Most sessions have relatively low page counts, but a smaller number extend far to the right. This helps explain why the means are higher than the medians.

There is a problem, however, if we compare the bar heights directly. The non-purchase group contains many more sessions. Also, although each histogram has forty bins, the bins cover different ranges and therefore have different widths.

**Transition to Slide 15:** To make the comparison more meaningful, I needed to use the same intervals and account for the unequal group sizes.

### Delivery cues

- Begin with the original figure, not the supporting statistics table.
- Point to the concentration of observations at low counts and then the right tails.
- Point to the vertical axes and explain why raw counts cannot be interpreted as relative frequencies across groups.
- Do not estimate exact bin frequencies or claim the shape establishes causation.
- Estimated delivery: 55–75 seconds including pauses and transition; confirm in personal rehearsal.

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

## Review record

- Verified the recorded right-skew finding against Lesson 9 and checked the two independent 40-bin histogram calls, axis labels, group sizes and original output path against the implementation and documentation.
- Confirmed the existing PNG in the live main-branch tree (blob 5e60628c490626cc5823f0e6a7ff5c1393ba931f, 45,528 bytes). Reused the original file via its relative path; no duplicate or regenerated image.
- Refined the speech to distinguish shape within each group from comparisons of raw bar heights, and to describe the documented association as consistent with earlier central-tendency summaries rather than proof of a mechanism.
- Confirmed continuity with Slide 13 and the already executed normalized histogram in Lesson 10. Editorial read-through completed. Fresh visual inspection of the binary PNG was blocked by the GitHub connector's UTF-8-only retrieval; actual image display, projection and personal rehearsal remain pending.

### Final review refinements

- Reconfirmed the original PNG path and unchanged blob SHA in the live main-branch tree; the relative Markdown image path resolves to the repository root figures directory.
- Added the actual group denominators to the visible comparison limitation, calculated the bin widths explicitly from the reported ranges, and refined the speech to connect the histogram shape to Slide 12's central-tendency results.
- Retained the original research figure and its original color scheme. Binary retrieval remains unavailable through the connector, and the original PNG was not found among the accessible conversation/library attachments. A direct visual display check remains necessary before classroom projection; no claim of fresh pixel inspection is made. The scientific content and file reference are ready; continue to Slide 15 without replacing the empirical image.

### Phase 03 speech continuity review

- Revised the spoken script as part of the complete phase read-through: removed repeated opening/transition explanations, retained documented findings, and used shorter, natural spoken sentences. Detailed preparation notes and original visuals remain intact. Timing is estimated; personal rehearsal and projection checks remain pending.

### Final deep speech review (Slides 13–17)

- Restored the explicit raw-count interpretation and the term right-skewed, linking the observed tails to Slide 12. Explained why independent ranges produce different bin widths, not merely that the widths differ. The original PNG remains the empirical figure; no fresh pixel-level inspection was performed.
- Reviewed the script against the documented lesson, implementation and neighboring slides. No research data, Python code or figure assets changed; personal rehearsal and projection remain pending.

## Source references

- [Lesson 9 — Original histograms](../../../docs/02_dataset_exploration/07_histogram_product_pages.md)
- [Lesson 7 — Summary statistics](../../../docs/02_dataset_exploration/05_mean_median_outliers.md)
- [Lesson 10 — Normalized histograms](../../../docs/02_dataset_exploration/08_normalized_histograms.md)
- [Original Python figure](../../../figures/product_pages_histogram.png)
- [Exploration implementation](../../../src/01_explore_dataset.py)
- [Slide 13](Slide_13_Percentiles_and_IQR.md)
- [Phase 03 narrative](../Phase_03_Exploratory_Data_Analysis_Narrative.md)
