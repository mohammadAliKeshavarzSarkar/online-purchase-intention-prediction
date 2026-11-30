# Slide 18 — Potential Data Leakage

**Phase:** 04 — Critical Research Investigation  
**Status:** Scientific and editorial review completed; ready for rehearsal  
**Presentation type:** Research progress report

## Full preparation notes (not displayed or read aloud)

Research question: Is PageValues associated with purchase outcome, and would its recorded value be legitimately available at the intended prediction time?

Lesson 12 reports an executed full-dataset analysis. The code copies X, appends Revenue, groups PageValues by outcome and computes summary statistics, the percentage strictly greater than zero, and Pearson correlation with Revenue converted to integer.

| Revenue | Sessions | Mean | Median | Min | Max | PageValues > 0 |
|---|---:|---:|---:|---:|---:|---:|
| False | 10,422 | 1.976 | 0.000 | 0 | 246.759 | 11.44% |
| True | 1,908 | 27.265 | 16.758 | 0 | 361.764 | 80.61% |

Pearson correlation (point-biserial because Revenue is binary) = 0.4925692952512103. The mean ratio is approximately 13.8 and the difference in positive-value proportions is 69.17 percentage points, calculated from rounded reported values. Positive means strictly greater than zero; these proportions are conditional on the observed purchase outcome, not purchase probabilities. No negative PageValues were reported. Zero proportions are about 88.56% and 19.39%, consistent with the zero median in the non-purchase group.

A marked association is a reason to investigate a feature, but is not sufficient evidence to establish leakage. If the value is derived solely from legitimate historical information available at the intended prediction time, it could be useful. If it incorporates the current transaction or otherwise unavailable outcome information, it could leak the target. The precise aggregation and attribution window are unresolved. The dataset contains session aggregates; early-session prediction is not established.

Proposed sensitivity/ablation comparison (not executed):
- Configuration A: all 17 raw input features, including PageValues.
- Configuration B: 16 raw input features, excluding PageValues.
- Same training partition, cross-validation folds, evaluation metrics and comparable model/tuning protocol. Fit preprocessing and any feature selection within each training fold; do not choose configurations using test scores.
- A performance difference would indicate sensitivity to the feature under that protocol, not prove leakage. A small difference would not prove safety either. Investigate construction and prediction-time availability independently. Excluding this feature does not establish that all remaining features are safe.

The PageValues analysis uses all rows, including the eventual test partition even after the split was created. This limits independence of later evaluation, and the split cannot undo earlier exposure. No classifier has been trained. No new experiment, model score, or leakage conclusion was introduced for this slide.

## Visible slide content

### Investigating Potential Data Leakage

![Observed within-outcome nonzero PageValues proportions, Pearson correlation and planned feature comparison](../figures/slide_18_potential_data_leakage.svg)

## Speaker notes — delivery script

To investigate this possibility, I first examined how PageValues differs between purchasing and non-purchasing sessions.

As the bars show, about eleven percent of non-purchasing sessions had a value above zero, compared with eighty-one percent of purchasing sessions. The Pearson correlation with Revenue was about zero point four nine.

The association is substantial, but it does not establish leakage. If PageValues includes information unavailable when a prediction is made, it could give the model an unfair advantage. We do not yet know exactly how the feature was constructed.

This analysis also included the test observations.

I plan to compare two configurations: all seventeen original features and sixteen without PageValues, using the same training cross-validation folds and metrics. A performance difference would show the feature's contribution under that protocol, not prove leakage.

**Transition to Phase 05:** Before making that comparison, I need to complete the preprocessing. I began with categorical encoding.

### Delivery cues

- Point to the observed bars first; say the percentages are within each outcome group.
- Emphasize that correlation measures association, not leakage or accuracy.
- Pause at the two proposed configurations; explicitly state that the experiment has not been performed.
- Estimated delivery: 65–85 seconds including pauses and transition; confirm in personal rehearsal.

### Possible professor questions

| Question | Answer |
|---|---|
| Does 80.61% mean that a positive PageValues value gives an 80.61% purchase probability? | No. It is the percentage of purchasing sessions with a positive recorded value, not the reverse conditional probability. |
| Does the correlation prove leakage? | No. It describes linear association with the binary target. Feature provenance and timing must be established. |
| Why compare models with and without PageValues? | To assess the sensitivity of predictive performance to the inclusion of this feature under identical validation conditions. |
| If performance drops without PageValues, is leakage confirmed? | No. A legitimate predictive feature can also improve performance. The comparison does not identify the source or timing of the information. |
| Why 17 versus 16 features? | These are raw input feature counts before categorical encoding, excluding the target. |
| Is the test set completely untouched? | No. Full-dataset EDA, including the PageValues analysis, included eventual test rows. Avoid further test-driven decisions. |
| Does removing PageValues guarantee a leakage-free model? | No. Other features and the preprocessing and evaluation process must also be audited. |
| Have you trained either configuration? | No. This is a proposed comparison; preprocessing and classifier training remain to be completed. |

## Visual instructions

- Use original editable SVG in the established navy, green and blue-gray design style.
- Show both observed percentages on a common zero-based percentage axis and label group denominators. Keep raw summary statistics in preparation notes.
- Separate observed evidence from the proposed experiment using a divider and a clearly marked unexecuted status.
- Do not invent model scores or imply that the correlation confirms leakage.

## Review record

- Reopened Lesson 12 and checked both summary rows, the reported Pearson coefficient, the 69.17 percentage-point difference, and both proportional SVG bar widths against the common zero-based scale. The correlation is displayed to three decimal places and spoken to two.
- Refined the speech to distinguish observed conditional proportions from a leakage conclusion. The proposed 17-versus-16 raw-feature comparison is explicitly unexecuted and cannot alone establish feature provenance.
- Confirmed the transition from Slide 17 and into categorical encoding. Full-dataset exploration and unresolved prediction-time availability remain explicit in the notes. No research data, code or experiments changed.
- SVG geometry, labels and hierarchy checked from source; fresh rendered display, projection and personal rehearsal remain pending.

### Phase 04 final speech continuity review

- Rechecked the analysis code: the PageValues summaries use X.copy() and the full target y after the split, not only X_train. The revised speech explicitly acknowledges this limitation. The comparison will use matched training folds and evaluation metrics, and cannot alone establish feature provenance or leakage.
- Refined the spoken script against the documented experiments and neighboring slides to remove repeated introductions and make the methodological argument easier to deliver. Preserved the distinction between observed findings, unresolved feature construction and planned modeling. No new experiments or changes to the original visual assets. Personal rehearsal and projection remain pending.

### Final five-slide speech review

- Distinguished the initial association analysis from a provenance investigation; explained leakage in terms of information unavailable at prediction time. Retained the explicit full-dataset exposure, proposed comparison and limitation of the ablation.
- Read against the preceding and following slides and original figure source. No empirical results, figure assets or implementation files changed. Personal rehearsal and projection remain pending.

## Source references

- [Lesson 12 — PageValues and potential leakage](../../../docs/02_dataset_exploration/10_pagevalues_and_leakage.md)
- [Lesson 11 — Training and testing split](../../../docs/02_dataset_exploration/09_train_test_split.md)
- [Preparation implementation](../../../src/02_prepare_data.py)
- [Slide 17](Slide_17_Understanding_PageValues.md)
- [Phase 04 narrative](../Phase_04_Critical_Research_Investigation_Narrative.md)
