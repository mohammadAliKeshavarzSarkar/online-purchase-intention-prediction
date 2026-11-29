# Phase 03 — Exploratory Data Analysis: Master Speech

**Status:** Final phase-level scientific and editorial review completed; ready for personal rehearsal. Original PNG display checks for Slides 14–15 remain pending.

**Spoken word count:** 592. Estimated delivery: approximately 5–7 minutes including brief pauses and figure-pointing; total presentation time remains unspecified. Headings are delivery cues, not spoken words.

## Slide 10 — Visitor Behavior

I started with a question: are returning-visitor sessions more likely to end in a purchase?

To compare the groups fairly, I calculated the percentage of sessions that resulted in a purchase.

The new-visitor group had a purchase rate of 24.9 percent, compared with 13.9 percent for returning visitors. Yet returning visitors accounted for more purchases in total because their group was much larger.

The Other category contains only 85 sessions, so its rate needs particular caution.

Would this difference remain if I compared the groups within the same month?

## Slide 11 — Monthly Purchase Patterns

To explore that question, I calculated the purchase rates separately for each month.

New-visitor sessions had higher rates in nine of the ten months represented in the dataset. Look at May and October: the gap is much wider in May, so the difference is not constant.

February is the exception, but there was only one new-visitor session in that month. Its zero percent rate provides very limited evidence.

The pattern is not confined to one month, but this comparison cannot establish causality.

I then turned to another behavioral feature: the number of product-page visits.

## Slide 12 — Descriptive Statistics: Mean, Median and Outliers

Purchasing sessions averaged about 48 product-page visits, compared with 29 for non-purchasing sessions. The median also differed: 29 versus 16 visits.

What interested me was that the largest observed count, 705, actually belonged to a non-purchasing session.

In both groups, the mean is higher than the median. This suggests possible right skew, because large values can influence the mean. But an unusually high value is not automatically a data error.

To see more than the average, I examined how widely the observations were spread.

## Slide 13 — Percentiles and Interquartile Range (IQR)

This figure summarizes four percentiles for each group. The shaded box runs from the twenty-fifth to the seventy-fifth percentile. The line inside marks the median, and the separate dot marks the ninety-fifth percentile.

Notice that purchasing sessions have higher values at all four reported percentiles. For example, roughly three quarters of purchasing sessions recorded 57 visits or fewer, compared with 35 for non-purchasing sessions. The box is also wider: the interquartile range, or IQR, is 42 visits for purchasing sessions and 29 for non-purchasing sessions.

This tells us that the central part of the purchase distribution is more spread out in page-count units.

To examine the overall shape, I created histograms for both groups.

## Slide 14 — Product-Page Visits: Original Histogram

The left histogram shows non-purchasing sessions, and the right shows purchasing sessions. Both have a concentration of observations at lower page counts and long right tails. This is consistent with the differences between the means and medians.

But I noticed a problem with comparing the two panels. There are 10,422 non-purchasing sessions and only 1,908 purchasing sessions. Also, the two histograms use different bin widths, even though each contains forty bins.

I therefore needed a common set of intervals and a comparable frequency scale.

## Slide 15 — Product-Page Visits: Normalized Histogram

In this revised histogram, both groups use the same ten-visit intervals. Each bar shows the percentage of its own outcome group that falls within that interval.

Low page counts are more common among non-purchasing sessions, while purchasing sessions have higher percentages in several moderate and higher intervals. But there is substantial overlap, so this feature alone does not perfectly separate the outcomes.

Notice that the displayed range ends at 210 visits. Higher counts are not shown, but they remain in the dataset and in the percentage denominators.

These exploratory findings help identify features worth investigating, but they do not establish predictive performance. I then created a stratified train-test split to structure the subsequent evaluation. However, I had already explored the full dataset, and that remains a limitation.

## Review and rehearsal notes

- All six scripts have been refined together to avoid repeated introductions, reduce spoken numerical detail where the figure already shows it, and create a continuous research narrative. This master speech is synchronized with the latest individual slide scripts, with transition labels removed.
- The speech retains the observed purchase-rate differences, February sample-size limitation, mean/median and maximum comparisons, quantile and IQR interpretation, original histogram limitations, and normalized histogram denominator and display-range caveats.
- Preserve the distinction between association and causation, between within-group percentages and purchase probability, and between histogram normalization and feature scaling. The observed overlap does not establish out-of-sample performance.
- Prior exploration included the eventual test partition. The subsequent split does not remove that limitation; PageValues leakage remains unproven.
- Original PNG references for Slides 14 and 15 are verified in GitHub. Direct binary inspection remains unavailable through the connector; check display before projection. No visual assets, research data, implementation files or experiments were changed in this speech review.
- Rehearse aloud with the figures, then adjust timing when the total presentation duration is confirmed. The editorial read-through is not a personal rehearsal.

## Slide references

- [Slide 10 — Visitor Behavior](slides/Slide_10_Visitor_Behavior.md)
- [Slide 11 — Monthly Purchase Patterns](slides/Slide_11_Monthly_Purchase_Patterns.md)
- [Slide 12 — Descriptive Statistics: Mean, Median and Outliers](slides/Slide_12_Descriptive_Statistics.md)
- [Slide 13 — Percentiles and Interquartile Range (IQR)](slides/Slide_13_Percentiles_and_IQR.md)
- [Slide 14 — Product-Page Visits: Original Histogram](slides/Slide_14_Original_Histogram.md)
- [Slide 15 — Product-Page Visits: Normalized Histogram](slides/Slide_15_Normalized_Histogram.md)
