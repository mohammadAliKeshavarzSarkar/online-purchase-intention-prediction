# Phase 03 — Exploratory Data Analysis: Master Speech

**Status:** Consolidated six scientifically and editorially reviewed scripts; ready for personal rehearsal. Original PNG display checks for Slides 14–15 remain pending.

**Spoken word count:** 725. Estimated delivery: approximately 6–8 minutes including brief pauses; total presentation time has not yet been specified. Headings are delivery cues, not spoken words.

## Slide 10 — Visitor Behavior

I first asked whether returning-visitor sessions were more likely to end in a purchase than new-visitor sessions.

To answer this, I divided the number of purchasing sessions in each visitor group by its total number of sessions.

The results show that new-visitor sessions had a purchase rate of 24.9 percent, compared with 13.9 percent for returning-visitor sessions. However, returning-visitor sessions accounted for more purchases in total because that group was much larger.

The Other category contains only eighty-five sessions, so its rate deserves particular caution.

These are descriptive associations, not causal effects.

I next examined whether this pattern persisted when comparing sessions within the same month.

## Slide 11 — Monthly Purchase Patterns

After comparing the overall purchase rates, I wanted to know whether the visitor-type pattern persisted within individual months.

For each month, I divided the number of purchasing sessions by the total sessions in each visitor group.

New-visitor sessions had a higher observed purchase rate in nine of the ten represented months. The difference was not constant: in May, the rates were 27.6 and 9.1 percent, while in October they were 22.6 and 20.5 percent, respectively.

February was the exception, but the new-visitor group contained only one session. Its zero percent purchase rate therefore provides very limited evidence.

This suggests that the overall association is not confined to a single month. However, the comparison does not establish causality or prove that visitor type will improve prediction.

I then examined how product-page browsing differed between purchasing and non-purchasing sessions.

## Slide 12 — Descriptive Statistics: Mean, Median and Outliers

I next examined the number of product-page visits in purchasing and non-purchasing sessions.

Purchasing sessions averaged about 48 visits, compared with 29 for non-purchasing sessions. However, unusually large values can influence the mean.

The medians show a similar difference: 29 visits for purchasing sessions and 16 for non-purchasing sessions.

Interestingly, the highest observed count was 705 visits in a non-purchasing session, despite that group's lower mean.

In both groups, the mean is higher than the median. This is consistent with possible right skew, but it does not establish the distribution's shape. Extreme observations are not necessarily errors.

To understand the spread beyond these central values, I examined percentiles and the interquartile range.

## Slide 13 — Percentiles and Interquartile Range (IQR)

To understand the distribution beyond the mean, I calculated four percentiles for each purchase-outcome group.

The shaded boxes extend from the twenty-fifth to the seventy-fifth percentile. The line inside each box marks the median, and the separate dot marks the ninety-fifth percentile.

Purchasing sessions have higher values at all four reported percentiles. For example, approximately three quarters of purchasing sessions recorded 57 product-page visits or fewer, compared with 35 for non-purchasing sessions.

The interquartile range is the width of each box: 42 visits for purchasing sessions and 29 for non-purchasing sessions. This indicates greater absolute spread in the middle half of the purchase group.

These summaries describe selected points. To inspect the shape of the distributions directly, I created histograms for both groups.

## Slide 14 — Product-Page Visits: Original Histogram

After examining the percentiles, I visualized the distribution of product-page visits using two histograms.

The left panel shows non-purchasing sessions, and the right panel shows purchasing sessions. Both distributions are strongly right-skewed: many sessions have relatively low page counts, while a smaller number extend into long right tails.

This is consistent with our earlier observation that the means exceed the medians; large page counts can pull the averages upward.

However, the raw bar heights are not directly comparable. The non-purchase group contains 10,422 sessions, compared with 1,908 purchasing sessions. Although both panels use forty bins, their bin widths are different.

To make the comparison more meaningful, I used shared bin boundaries and expressed the frequencies as percentages within each outcome group.

## Slide 15 — Product-Page Visits: Normalized Histogram

To address the limitations of the previous histograms, I used the same ten-visit intervals for both groups and expressed the frequencies as percentages.

Each bar represents the percentage of its own outcome group within a particular interval. This makes the comparison more meaningful despite the unequal group sizes.

Low page counts are more common among non-purchasing sessions, while purchasing sessions have higher percentages in several moderate and higher intervals. However, the distributions overlap substantially, so page count alone does not perfectly separate the outcomes.

The displayed range ends at 210 visits. Larger observations remain in the dataset, and each percentage uses its full group denominator.

Having explored these descriptive patterns, I moved toward a more controlled evaluation strategy, beginning with a stratified training and testing split.

## Review and rehearsal notes

- Each script was extracted from the latest reviewed slide file on main, including the refinements to Slides 11, 13 and 14. Transition labels removed; wording retained.
- Narrative: compare visitor groups, challenge the pattern across months, investigate central tendency and spread, inspect distribution shape, improve comparability by shared bins and within-group percentages, then move toward the evaluation split.
- Use the original Python PNGs on Slides 14 and 15. Both references are verified, but direct binary inspection was unavailable through the connector; open them before projection.
- Findings describe the previously explored full dataset, including the eventual test partition. They are not causal or predictive performance claims. PageValues leakage remains unproven. No new model or experiment is reported.
- Rehearse the complete phase aloud and adjust timing only after the total presentation duration is confirmed.

## Slide references

- [Slide 10 — Visitor Behavior](slides/Slide_10_Visitor_Behavior.md)
- [Slide 11 — Monthly Purchase Patterns](slides/Slide_11_Monthly_Purchase_Patterns.md)
- [Slide 12 — Descriptive Statistics: Mean, Median and Outliers](slides/Slide_12_Descriptive_Statistics.md)
- [Slide 13 — Percentiles and Interquartile Range (IQR)](slides/Slide_13_Percentiles_and_IQR.md)
- [Slide 14 — Product-Page Visits: Original Histogram](slides/Slide_14_Original_Histogram.md)
- [Slide 15 — Product-Page Visits: Normalized Histogram](slides/Slide_15_Normalized_Histogram.md)
