# Slide 15 — Product-Page Visits: Normalized Histogram

**Phase:** 03 — Exploratory Data Analysis  
**Status:** Scientific and editorial review completed; original PNG reference verified; ready for rehearsal (visual display check pending)  
**Presentation type:** Research progress report

## Full preparation notes (not displayed or read aloud)

Research question: How do the product-page visit distributions differ when outcome groups are compared on the same bin boundaries and percentage scale?

The executed Lesson 10 experiment uses the existing original Python-generated figure, figures/product_pages_normalized.png. The implementation defines shared bin edges with np.arange(0, 211, 10), giving 22 edges and 21 equal-width bins from 0 to 210 visits. Under the histogram convention, intervals are left-inclusive and right-exclusive except for the final bin, which includes its right endpoint (210).

Each non-purchasing observation receives weight 100/10422 and each purchasing observation receives weight 100/1908. For an interval B and outcome group g:

`h_g(B) = 100 × n_g(B) / N_g`

Here N_g is the total number of sessions in the outcome group and n_g(B) is the number of that group's sessions in B. These are percentages of sessions falling within a visit-count interval, conditional on the outcome group, not purchase probabilities given that interval. The bars are not probability densities, and this histogram normalization is not numerical feature scaling for machine learning.

| Property | Original histograms (Slide 14) | Normalized histogram (Slide 15) |
|---|---|---|
| Horizontal bins | 40 per group, independently determined | 21 shared ten-visit bins |
| Vertical axis | Raw session counts | Percent of each full outcome group |
| Group comparison | Limited by different denominators and bins | Directly comparable within the displayed intervals |
| Displayed range | Each group's full observed range | 0–210 visits; larger counts not plotted |

Documented Lesson 10 observations:
- The first interval (0 to below 10 visits) contains approximately 35% of non-purchasing sessions and 12% of purchasing sessions, as visually estimated in the prior lesson. These are not exact bin counts or freshly measured values.
- Purchasing sessions have higher within-group percentages in several moderate and higher displayed intervals, notably around 20–40 visits.
- The two outcome distributions overlap substantially; page count alone does not perfectly separate the observed outcomes.
- The full distributions have long right tails, documented on Slide 14.

The underlying data are not filtered by the plot's bin limits. Sessions with counts above 210 remain in the data and in the denominators; their weights are not shown in the plotted bars. The visible percentages therefore need not sum to 100% in each group. Do not infer the exact omitted mass from the available notes. This plot improves visual comparability, not predictive accuracy. It cannot establish causation, feature availability at prediction time or out-of-sample predictive performance.

Earlier exploratory work used all rows, including the eventual test partition. The subsequent train/test split does not erase this limitation; use training-only validation for model selection and preprocessing. PageValues leakage remains unproven. No new experiment, model fitting, data filtering or replotting was performed for this slide.

## Visible slide content

### Making the Distributions Comparable

**Shared 10-visit bins · Percentage of each outcome group**

![Original Python-generated normalized histogram with shared bins and within-group percentage frequencies](../../../figures/product_pages_normalized.png)

**Different browsing patterns, substantial overlap.**

*Display: 0–210 visits; larger counts remain in the data and denominators. Source: Lesson 10.*

## Speaker notes — delivery script

I addressed both problems by using shared ten-visit intervals and expressing the frequencies as percentages within each group.

This means that a bar represents the proportion of sessions in its own outcome group, not the probability of purchasing.

The blue bars are for non-purchasing sessions, and the orange bars are for purchasing sessions. Low page counts are more common in the non-purchase group, while the purchase group has higher percentages in several intervals, including around twenty to forty visits.

There is still substantial overlap between the distributions. These patterns motivate further investigation, but they do not tell us how accurately a model can predict purchases.

The plot ends at 210 visits. Larger counts remain in the dataset and in the percentage denominators.

**Transition to Phase 04:** To evaluate a future model, I then introduced a training and testing split.

### Delivery cues

- Point to the shared horizontal intervals and the percentage y-axis.
- Identify blue as no purchase and orange as purchase, following the actual Python figure rather than the custom SVG palette.
- Explain that each bar uses its own group's full denominator. It is not the probability of purchasing given a page count.
- Point to the low-count region, the intervals around 20–40 visits, and the overlap; do not state visual estimates as exact values.
- Mention the 210-visit display boundary and that observations beyond it remain in the dataset.
- Estimated delivery: 65–85 seconds including pauses and transition; confirm in personal rehearsal.

### Possible professor questions

| Question | Answer |
|---|---|
| Why use shared bins? | Both groups are compared over exactly the same page-count intervals. |
| Why use percentages instead of counts? | The groups have unequal sample sizes; percentages use each full group as its denominator. |
| Does a 12% purchase-group bar mean a 12% purchase probability? | No. It means about 12% of purchasing sessions fall in that interval; the conditioning direction differs. |
| Do the bars sum to 100%? | Not necessarily in the displayed range, because weights for values above 210 are not plotted. |
| Did you delete observations beyond 210? | No. They are outside the plotted bin range and remain in the dataset and denominators. |
| Does normalization here scale the input feature? | No. Only the plotted frequencies are weighted; ProductRelated remains in its original units. |
| Does overlap imply the feature is useless? | No. It does not perfectly separate the observed outcomes by itself; predictive usefulness still requires evaluation. |
| Is 35% versus 12% an exact measured result? | No. Lesson 10 reports these as approximate visual estimates, not exact computed bin counts. |

## Visual instructions

- Use the authentic existing research PNG unchanged. Retain its original colors, legend, axes and title. Match the surrounding slide title, margins and typography to our navy/green presentation style; do not recolor or recreate empirical bars.
- Use the figure as the main visual, with the method subtitle and one takeaway.
- Keep the display-range caveat visible below the figure.
- Repository existence and output path are verified. Direct binary retrieval returned a UTF-8 decoding error, so a fresh visual display check is pending; rely on documented prior observations rather than claiming a new pixel-level review.

## Review record

- Verified shared bin construction, 22 boundaries and 21 intervals, weighting denominators, original file path and the full-group interpretation against Lesson 10 and the implementation.
- Confirmed that the plotted percentages are outcome-conditional frequencies, not posterior purchase probabilities, probability densities, or scaled feature values. Preserved the display-range caveat and labeled previously reported first-bin percentages as approximate visual estimates only.
- Verified the original PNG in the live main-branch tree (blob c227b586134d4be1a131d39a183f430e332702f3, 43,885 bytes). Linked it unchanged; binary retrieval failed with a UTF-8 decoding error, so a new visual display inspection remains pending.
- Refined delivery to distinguish descriptive overlap from predictive model results. Confirmed continuity with Slide 14 and the planned Phase 04 split; no new experiment or claim of causal effect was introduced. Personal rehearsal remains pending.

### Phase 03 speech continuity review

- Revised the spoken script as part of the complete phase read-through: removed repeated opening/transition explanations, retained documented findings, and used shorter, natural spoken sentences. Detailed preparation notes and original visuals remain intact. Timing is estimated; personal rehearsal and projection checks remain pending.

### Final deep speech review (Slides 13–17)

- Explained the denominator and conditioning direction, named the actual plotted colors, and used the documented qualitative 20–40 interval finding rather than treating earlier visual estimates as exact measurements. Avoided claiming that grouped-bin overlap alone proves impossibility of perfect classification at individual integer counts. Moved the spoken test-exposure caveat to Slide 16 while retaining it in preparation notes.
- Reviewed the script against the documented lesson, implementation and neighboring slides. No research data, Python code or figure assets changed; personal rehearsal and projection remain pending.

## Source references

- [Lesson 10 — Normalized histograms](../../../docs/02_dataset_exploration/08_normalized_histograms.md)
- [Lesson 9 — Original histograms](../../../docs/02_dataset_exploration/07_histogram_product_pages.md)
- [Original normalized histogram PNG](../../../figures/product_pages_normalized.png)
- [Exploration implementation](../../../src/01_explore_dataset.py)
- [Slide 14](Slide_14_Original_Histogram.md)
- [Phase 03 narrative](../Phase_03_Exploratory_Data_Analysis_Narrative.md)
