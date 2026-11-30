# Slide 13 — Percentiles and Interquartile Range (IQR)

**Phase:** 03 — Exploratory Data Analysis  
**Status:** Scientific and editorial review completed; ready for rehearsal  
**Presentation type:** Research progress report

## Full preparation notes (not displayed or read aloud)

Research question: How are product-page visits distributed within purchase and non-purchase sessions beyond their averages?

The executed Lesson 8 experiment grouped ProductRelated by Revenue and computed quantiles at 0.25, 0.50, 0.75 and 0.95 using pandas groupby quantile. The following values are documented observations; IQR is calculated from the reported quartiles.

| Outcome | Q1 (25th) | Median (50th) | Q3 (75th) | P95 (95th) | IQR (Q3 − Q1) |
|---|---:|---:|---:|---:|---:|
| No purchase | 6 | 16 | 35 | 97 | 29 |
| Purchase | 15 | 29 | 57 | 159 | 42 |

A percentile is a cutoff at or below which approximately that proportion of observations lies. With discrete counts and ties, the exact fraction at or below a reported quantile need not equal the named percentile. Q1–Q3 spans the middle half in the quantile sense. IQR measures the width of this interval in original page-count units, not a percentage or the number of observations.

The purchase group has higher values at every reported percentile and greater absolute IQR (42 versus 29). Its median is 29 versus 16 and its P95 is 159 versus 97. These are comparisons of the separate groups' empirical summaries; they do not establish dominance at every quantile, absence of overlap, statistical significance or causal effects. Previously documented maxima of 705 and 534 substantially exceed the respective P95 values. This is consistent with long right tails, not evidence of invalid data. No formal outlier flags or removal rules were executed.

The graphic is a custom quantile-interval diagram, not a conventional boxplot. Rectangles extend from Q1 to Q3, vertical lines indicate medians, and isolated markers indicate P95. No whiskers, density curves or individual observations are inferred. Maximum values are omitted from the visual to keep the quantile scale legible.

This is descriptive full-dataset exploration, including the eventual test partition. Predictive performance and prediction-time availability have not been established; PageValues leakage remains unresolved. No new experiment is performed.

## Visible slide content

### Beyond the Average: Understanding the Spread

Product-page visits by purchase outcome

![Quantile intervals, medians and separate P95 markers for purchase and no-purchase sessions, with calculated IQR values](../figures/slide_13_percentiles_and_iqr.svg)

*Source: documented Lesson 8 experiment.*

## Speaker notes — delivery script

To understand the spread of product-page visits, I calculated four percentiles for each outcome group.

The shaded box represents the middle half of the distribution, from the first to the third quartile. The line inside marks the median. The separate dot marks the ninety-fifth percentile, not an individual outlier.

Purchasing sessions have higher values at all four reported percentiles. For example, roughly three quarters of purchasing sessions recorded 57 visits or fewer, compared with 35 for non-purchasing sessions.

The width of each box is the interquartile range, or IQR. It is calculated by subtracting the first quartile from the third. Here, it is 42 visits for purchasing sessions and 29 for non-purchasing sessions. So the middle half of the purchase group spans a wider range of page counts.

**Transition to Slide 14:** These summaries are useful, but they do not show the full distribution.

### Delivery cues

- Explain the rectangle, line and dot before comparing the two groups.
- Point to the Q3 values of 35 and 57, then explain Q3 minus Q1 using the IQR cards; leave the remaining exact values for questions.
- Stress that percentages refer to sessions within each group, not the entire dataset.
- Estimated delivery: 65–85 seconds including pauses and transition; confirm in personal rehearsal.

### Possible professor questions

| Question | Answer |
|---|---|
| What does Q3=57 mean? | Approximately three quarters of purchasing sessions have 57 visits or fewer; ties can affect the exact fraction. |
| What is IQR? | Q3 minus Q1, the width of the central quantile interval in page-count units. |
| Why compare IQR instead of just the range? | IQR describes the middle half and is less affected by extreme observations than the minimum-to-maximum range. |
| Does 42 mean 42% of sessions? | No. It means a width of 42 product-page visits. |
| What is P95=159? | Approximately 95% of purchasing-session counts fall at or below 159, subject to ties. |
| Is the P95 marker an outlier? | No. It is a quantile cutoff; this visual does not classify individual observations. |
| Does higher IQR imply higher predictive usefulness? | No. It describes greater absolute spread, not predictive performance. |

## Visual instructions

- Use the shared zero-based page-count axis and the navy/green outcome palette from Slide 12.
- Explicitly distinguish Q1–Q3 boxes, median lines and P95 dots. Do not draw conventional whiskers from unknown bounds.
- Keep maximums, exact group sizes and detailed limitations in preparation notes.
- Preserve the narrative transition to the executed original histogram in Lesson 9.

## Review record

- Reopened Lesson 8 and checked all eight reported quantiles, both derived IQR values, the figure scale and marker positions, and consistency with the medians on Slide 12.
- Clarified that the rectangle is the Q1–Q3 interval and its width is the IQR; P95 is a percentile cutoff, not a whisker or an outlier marker.
- Confirmed that the histogram described in Lesson 9 was executed, so the transition uses past tense accurately.
- Kept the claims restricted to the reported quantiles and absolute spread. No new experiments or inferential claims were introduced.
- Editorial read-through and SVG source inspection completed; projected appearance and personal rehearsal remain pending.

### Final visual refinement

- Refined the existing editable SVG in the established navy/green presentation style, using a wider 1200 × 520 canvas, explicit labels and leader lines, aligned rows, shared linear scale and separate IQR summaries.
- Verified Q1, median, Q3 and P95 coordinates using the same linear mapping x = 230 + 5.5 × visits; both IQR calculations remain unchanged. Rendered and visually inspected the SVG locally for label clarity and alignment.
- Preserved the reviewed speaking script and source data. This is a quantile diagram based on documented observations, not a generated substitute for a measured histogram. The existing Python-generated histogram PNGs are reserved for Slides 14 and 15. Actual projection and personal rehearsal remain pending.

### Phase 03 speech continuity review

- Revised the spoken script as part of the complete phase read-through: removed repeated opening/transition explanations, retained documented findings, and used shorter, natural spoken sentences. Detailed preparation notes and original visuals remain intact. Timing is estimated; personal rehearsal and projection checks remain pending.

### Final deep speech review (Slides 13–17)

- Made the visual explanation self-contained: distinguished the central quantile interval, median and P95 marker; retained the approximate Q3 interpretation and explicitly defined IQR as Q3 minus Q1 in page-count units. Did not infer whiskers, outliers, or predictive utility.
- Reviewed the script against the documented lesson, implementation and neighboring slides. No research data, Python code or figure assets changed; personal rehearsal and projection remain pending.

## Source references

- [Lesson 8 — Percentiles and distributions](../../../docs/02_dataset_exploration/06_percentiles_and_distributions.md)
- [Lesson 7 — Descriptive statistics](../../../docs/02_dataset_exploration/05_mean_median_outliers.md)
- [Lesson 9 — Histograms](../../../docs/02_dataset_exploration/07_histogram_product_pages.md)
- [Exploration implementation](../../../src/01_explore_dataset.py)
- [Slide 12](Slide_12_Descriptive_Statistics.md)
- [Phase 03 narrative](../Phase_03_Exploratory_Data_Analysis_Narrative.md)
