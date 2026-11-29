# Slide 11 — Monthly Purchase Patterns

**Phase:** 03 — Exploratory Data Analysis  
**Status:** Scientific and editorial review completed; ready for rehearsal  
**Presentation type:** Research progress report

## Full preparation notes (not displayed or read aloud)

Research question: Does the observed new-versus-returning purchase-rate difference persist within represented months?

The executed code groups the full dataset by Month and VisitorType, then aggregates Boolean Revenue using count, sum and mean. The purchase rate is purchases divided by sessions in the same month and visitor category, multiplied by 100. The original output includes Other; this chart focuses on the two groups compared on Slide 10.

| Month | New sessions | New purchases | New rate | Returning sessions | Returning purchases | Returning rate |
|---|---:|---:|---:|---:|---:|---:|
| Feb | 1 | 0 | 0.00% | 183 | 3 | 1.64% |
| Mar | 232 | 36 | 15.52% | 1675 | 156 | 9.31% |
| May | 319 | 88 | 27.59% | 3045 | 277 | 9.10% |
| June | 30 | 7 | 23.33% | 257 | 22 | 8.56% |
| Jul | 54 | 11 | 20.37% | 378 | 55 | 14.55% |
| Aug | 72 | 21 | 29.17% | 361 | 55 | 15.24% |
| Sep | 108 | 28 | 25.93% | 340 | 58 | 17.06% |
| Oct | 124 | 28 | 22.58% | 425 | 87 | 20.47% |
| Nov | 419 | 128 | 30.55% | 2557 | 629 | 24.60% |
| Dec | 335 | 75 | 22.39% | 1330 | 128 | 9.62% |

New visitors have higher observed rates in nine of the ten represented months. February is the exception: zero purchases among one new-visitor session versus three purchases among 183 returning-visitor sessions. In May the gap is about 18.49 percentage points, in October 2.11 points, and in November 5.95 points, calculated from the displayed rounded rates.

This is a descriptive subgroup comparison, not a causal estimate, significance test or adjustment for all confounders. Month alone does not account for traffic sources, promotions or other differences. Session counts are not unique customer counts. January and April are absent, not zero-rate months. Other is omitted from this two-group chart but not removed from the dataset. Unequal group sizes and small denominators limit interpretation. Earlier full-dataset exploration included the eventual test partition. The findings do not establish predictive performance or resolve PageValues availability or leakage.

## Visible slide content

### Does the Visitor-Type Pattern Persist Across Months?

![Observed monthly purchase rates by new and returning visitor type, including the February small-sample warning](../figures/slide_11_monthly_purchase_patterns.svg)

*Source: documented Lesson 6 experiment.*

## Speaker notes — delivery script

After comparing visitor groups overall, I wanted to see whether the pattern persisted within individual months.

I grouped sessions by month and visitor type, then calculated the proportion of sessions in each group that resulted in a purchase.

The chart shows that new-visitor sessions had higher observed purchase rates in nine of the ten represented months. However, the size of the difference varies. In May, the rates were approximately 27.6 percent for new visitors and 9.1 percent for returning visitors, whereas in October they were much closer.

February was the exception, but its new-visitor group contained only one session. That zero percent rate is based on a single observation, so we should not treat it as a reliable estimate.

The overall pattern appears across most observed months, but this is descriptive evidence, not proof that visitor type causes purchases.

**Transition to Slide 12:** I then examined how product-page browsing differed between purchase and non-purchase sessions.

### Delivery cues

- Introduce the question, then follow the grouped bars.
- Point to May and October to explain variation in the size of the observed difference.
- Pause at February and emphasize the denominator.
- Estimated delivery: 70–90 seconds including transition and pauses; confirm through personal rehearsal.

### Possible professor questions

| Question | Answer |
|---|---|
| Why group by month? | To check whether the overall association is visible within represented months, rather than relying only on pooled rates. |
| Why does February need caution? | The new-visitor denominator is one; a single outcome cannot establish a reliable group pattern. |
| Why omit January and April? | They are not represented in the documented output; missing months are not zero purchase rates. |
| Why exclude Other from the chart? | To focus on the same two-category comparison as Slide 10, not to remove records from modeling. |
| Does grouping by month prove causality? | No. It is descriptive, with other possible confounders and unequal sample sizes. |
| Are the nine months statistically significant? | No significance tests or uncertainty intervals were executed. Nine of ten is a descriptive count only. |

## Visual instructions

Use a zero-based grouped bar chart on a common percentage axis. Preserve chronological order for represented months, display rates rounded to one decimal, distinguish the two series by consistent colors, and keep the February denominator warning visible. The figure is redrawn from the observed documented results, not a new experiment.

## Review record

- Checked all 20 plotted rates against Lesson 6 counts; the ten new-visitor groups total 1,694 sessions and 422 purchases, and the ten returning-visitor groups total 10,551 sessions and 1,470 purchases, reconciling with Slide 10.
- Confirmed the zero-based common scale, chronological represented-month labels, nine-of-ten observation, and explicit February denominator and absent-month caveats.
- Refined the delivery script to emphasize uncertainty in February and distinguish description from causation.
- Editorial read-through checked transition from Slide 10 and into Slide 12. SVG source was inspected; actual projected appearance and personal rehearsal remain pending.

## Source references

- [Lesson 6 — Monthly purchase rates](../../../docs/02_dataset_exploration/04_monthly_purchase_rates.md)
- [Lesson 5 — Purchase rates](../../../docs/02_dataset_exploration/03_purchase_rates_and_analytical_thinking.md)
- [Exploration implementation](../../../src/01_explore_dataset.py)
- [Slide 10](Slide_10_Visitor_Behavior.md)
- [Phase 03 narrative](../Phase_03_Exploratory_Data_Analysis_Narrative.md)
