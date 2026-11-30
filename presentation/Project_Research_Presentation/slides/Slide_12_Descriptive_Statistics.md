# Slide 12 — Descriptive Statistics: Mean, Median and Outliers

**Phase:** 03 — Exploratory Data Analysis  
**Status:** Scientific and editorial review completed; ready for rehearsal  
**Presentation type:** Research progress report

## Full preparation notes (not displayed or read aloud)

Research question: Does the average product-page count adequately describe a typical purchasing or non-purchasing session?

The documented Lesson 7 experiment grouped the full dataset by Revenue and summarized ProductRelated (product-page visits) with count, mean, median, minimum, maximum and standard deviation.

| Purchase outcome | Sessions | Mean | Median | Min | Max | Sample standard deviation |
|---|---:|---:|---:|---:|---:|---:|
| No purchase | 10,422 | 28.71 | 16 | 0 | 705 | 40.74 |
| Purchase | 1,908 | 48.21 | 29 | 0 | 534 | 58.27 |

The mean is the arithmetic average; the median is the middle of the ordered observations (or the average of the two middle observations for even sample sizes). The mean is more sensitive to extremes. A hypothetical example, not actual project data: [2, 3, 4, 5, 100] has mean 22.8 and median 4.

Purchase sessions have higher mean and median counts. The observed means differ by about 19.50 visits and the medians by 13 visits. In both groups the mean exceeds the median, consistent with possible right skew, but not sufficient to prove distribution shape. The non-purchase group has the larger observed maximum, although its mean is lower. A maximum does not identify a formally defined outlier or an erroneous value. The two groups have unequal sample sizes; maxima are sensitive to sample size and extreme observations.

Pandas groupby std uses sample standard deviation by default (ddof=1). The purchase group has greater absolute spread in page-count units, not necessarily greater relative variability. Standard deviation is not a confidence interval or standard error. Keep these values in preparation notes; the next slides explain spread and distributions.

These descriptive findings are based on full-dataset exploration, including the eventual test partition. They establish neither causality, out-of-sample predictive utility nor early-session feature availability. PageValues leakage remains unresolved. No new experiment, formal outlier test or removal decision has been performed.

## Visible slide content

### Does the Mean Tell the Whole Story?

Product-page visits by purchase outcome

![Mean and median by purchase outcome on a common zero-based axis, with separate maximum-value cards](../figures/slide_12_descriptive_statistics.svg)

*Source: documented Lesson 7 experiment.*

## Speaker notes — delivery script

I wanted to know whether the number of product-page visits differs between purchasing and non-purchasing sessions.

The mean was about 48 visits for purchasing sessions, compared with 29 for non-purchasing sessions. However, the mean can be influenced by unusually large values.

So I also examined the median, which is less sensitive to extremes. The medians were 29 and 16 visits, respectively. Both measures show higher central values in purchasing sessions.

Interestingly, the largest individual count was 705 visits in a non-purchasing session, despite that group's lower mean.

In both groups, the mean exceeds the median. This is consistent with possible right skew, but it does not prove the shape of the distribution. Nor does an unusually high count automatically indicate an error.

**Transition to Slide 13:** To understand the distribution more fully, I needed to look beyond its central values.

### Delivery cues

- Point to the mean bars, then the medians, then the maximum counts.
- Emphasize that the mean and median describe groups, whereas the maximum describes an extreme observation.
- Do not describe the maxima as proven erroneous outliers.
- Estimated delivery: 55–75 seconds including pauses and transition; confirm in personal rehearsal.

### Possible professor questions

| Question | Answer |
|---|---|
| Why compare the median with the mean? | The median is less sensitive to extreme counts and provides a complementary measure of central tendency. |
| How can the group with a lower mean have the higher maximum? | A mean summarizes all observations, whereas a maximum is just the highest observed value. |
| Does 705 prove an error? | No. Validity and an appropriate outlier criterion must be investigated. |
| Does mean greater than median prove right skew? | No. It is consistent with possible right skew; inspect distributions directly. |
| Does 58.27 mean purchasing sessions are 58.27 pages above their mean? | No. It is a measure of absolute spread about the mean, in page-count units. |
| Does a higher median prove browsing causes purchases? | No. The comparison is descriptive; temporal availability and other factors matter. |

## Visual instructions

- Use a common zero-based scale for mean and median. Match Slide 08 outcome colors: navy for non-purchase, green for purchase.
- Display maximum values separately with explicit labels, not as bars on the central-tendency axis.
- Do not display invented individual observations, outlier markers or an unverified distribution shape.
- Reserve percentiles, IQR and histogram analysis for Slides 13–15.

## Review record

- Rechecked all six descriptive statistics for both outcome groups against Lesson 7 and confirmed that the session counts total 12,330.
- Checked the common zero-based scale and bar widths for the four central-tendency values. The observed maxima are separately labeled and not represented on that scale.
- Refined the speaking script to distinguish evidence consistent with right skew from proof of distribution shape, and to avoid classifying maxima as proven outliers.
- Confirmed the transition from Slide 11 and toward Slide 13. SVG source and textual delivery reviewed; projected appearance and personal rehearsal remain pending.

### Phase 03 speech continuity review

- Revised the spoken script as part of the complete phase read-through: removed repeated opening/transition explanations, retained documented findings, and used shorter, natural spoken sentences. Detailed preparation notes and original visuals remain intact. Timing is estimated; personal rehearsal and projection checks remain pending.

### Final deep speech review (Slides 08–12)

- Clarified the reason for computing the median after the mean and interpreted the agreement in central values without inferring causal or predictive effects. Distinguished a maximum from a formally identified outlier and possible skew from verified distribution shape.
- Checked against the relevant documented lesson and SVG source, with continuity into neighboring slides. No research data, Python implementation or figure assets changed. Personal rehearsal and projection remain pending.

## Source references

- [Lesson 7 — Mean, median and outliers](../../../docs/02_dataset_exploration/05_mean_median_outliers.md)
- [Lesson 8 — Percentiles and distributions](../../../docs/02_dataset_exploration/06_percentiles_and_distributions.md)
- [Exploration implementation](../../../src/01_explore_dataset.py)
- [Slide 11](Slide_11_Monthly_Purchase_Patterns.md)
- [Phase 03 narrative](../Phase_03_Exploratory_Data_Analysis_Narrative.md)
