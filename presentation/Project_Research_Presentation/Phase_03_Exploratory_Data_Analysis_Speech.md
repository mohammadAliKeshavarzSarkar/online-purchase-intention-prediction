# Phase 03 — Exploratory Data Analysis: Master Speech

**Status:** Final phase-level scientific and editorial review completed; ready for personal rehearsal. Original PNG display checks for Slides 14–15 remain pending.

**Spoken word count:** 782. Estimated delivery: approximately 6–8 minutes including brief pauses and figure-pointing; total presentation time remains unspecified. Headings are delivery cues, not spoken words.

## Slide 10 — Visitor Behavior

My first question was whether sessions from returning visitors were more likely to end in a purchase than sessions from new visitors.

To investigate this, I divided the number of purchasing sessions in each visitor group by the total number of sessions in that group.

The result was interesting. New-visitor sessions had a purchase rate of 24.9 percent, compared with 13.9 percent for returning visitors.

Yet returning visitors contributed 1,470 purchasing sessions, compared with 422 for new visitors. Their group was much larger, which explains why the higher count and the lower rate can coexist.

The Other category contains only 85 sessions, so I interpret its rate cautiously.

Would the same pattern remain if I compared new and returning visitors within each month?

## Slide 11 — Monthly Purchase Patterns

I grouped the sessions by both month and visitor type, and calculated a separate purchase rate for each group.

New-visitor sessions had a higher observed purchase rate in nine of the ten months represented in the dataset.

The size of the difference varied. In May, the rates were about 27.6 percent for new visitors and 9.1 percent for returning visitors. In October, they were much closer: 22.6 and 20.5 percent.

February was the exception. However, there was only one new-visitor session that month, and it did not end in a purchase. A zero percent rate based on one session is very limited evidence.

The overall pattern is therefore visible across most represented months, but other factors could still explain the difference.

I then examined another behavioral feature: the number of product-page visits.

## Slide 12 — Descriptive Statistics: Mean, Median and Outliers

I wanted to know whether the number of product-page visits differs between purchasing and non-purchasing sessions.

The mean was about 48 visits for purchasing sessions, compared with 29 for non-purchasing sessions. However, the mean can be influenced by unusually large values.

So I also examined the median, which is less sensitive to extremes. The medians were 29 and 16 visits, respectively. Both measures show higher central values in purchasing sessions.

Interestingly, the largest individual count was 705 visits in a non-purchasing session, despite that group's lower mean.

In both groups, the mean exceeds the median. This is consistent with possible right skew, but it does not prove the shape of the distribution. Nor does an unusually high count automatically indicate an error.

To understand the distribution more fully, I needed to look beyond its central values.

## Slide 13 — Percentiles and Interquartile Range (IQR)

To understand the spread of product-page visits, I calculated four percentiles for each outcome group.

The shaded box represents the middle half of the distribution, from the first to the third quartile. The line inside marks the median. The separate dot marks the ninety-fifth percentile, not an individual outlier.

Purchasing sessions have higher values at all four reported percentiles. For example, roughly three quarters of purchasing sessions recorded 57 visits or fewer, compared with 35 for non-purchasing sessions.

The width of each box is the interquartile range, or IQR. It is calculated by subtracting the first quartile from the third. Here, it is 42 visits for purchasing sessions and 29 for non-purchasing sessions. So the middle half of the purchase group spans a wider range of page counts.

These summaries are useful, but they do not show the full distribution.

## Slide 14 — Product-Page Visits: Original Histogram

To see the shape of the distributions, I plotted these two histograms using the original session counts.

The left panel represents non-purchasing sessions, and the right represents purchasing sessions. Both distributions are right-skewed. Most sessions have relatively low page counts, but a smaller number extend far to the right. This helps explain why the means are higher than the medians.

There is a problem, however, if we compare the bar heights directly. The non-purchase group contains many more sessions. Also, although each histogram has forty bins, the bins cover different ranges and therefore have different widths.

To make the comparison more meaningful, I needed to use the same intervals and account for the unequal group sizes.

## Slide 15 — Product-Page Visits: Normalized Histogram

I addressed both problems by using shared ten-visit intervals and expressing the frequencies as percentages within each group.

This means that a bar represents the proportion of sessions in its own outcome group, not the probability of purchasing.

The blue bars are for non-purchasing sessions, and the orange bars are for purchasing sessions. Low page counts are more common in the non-purchase group, while the purchase group has higher percentages in several intervals, including around twenty to forty visits.

There is still substantial overlap between the distributions. These patterns motivate further investigation, but they do not tell us how accurately a model can predict purchases.

The plot ends at 210 visits. Larger counts remain in the dataset and in the percentage denominators.

To evaluate a future model, I then introduced a training and testing split.

## Review and rehearsal notes

- Deep speech review of Slides 10–12 completed: clarified conditional purchase rates, month-specific denominators and central tendency versus extremes. All six Phase 03 scripts have now received the deep review.

- Deep speech review of Slides 13–17 synchronized the revised sections; preserved all other slide scripts. Original PNG visual display checks and personal rehearsal remain pending.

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
