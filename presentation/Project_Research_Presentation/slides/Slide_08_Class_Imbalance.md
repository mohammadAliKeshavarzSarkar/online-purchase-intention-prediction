# Slide 08 — Class Imbalance

**Phase:** 02 — Understanding the Dataset  
**Status:** Scientific and editorial review completed; ready for rehearsal  
**Presentation type:** Research progress report

## Full preparation notes (not displayed or read aloud)

Lesson 3 reports 10,422 Revenue=False and 1,908 Revenue=True sessions. These are observed counts, not predictions. Their sum is 12,330. Purchase is the positive class.

| Outcome | Count | Percentage |
|---|---:|---:|
| No purchase | 10,422 | 84.53% |
| Purchase | 1,908 | 15.47% |

The majority-to-minority ratio is approximately 5.46:1. For an illustrative deterministic rule predicting False for every observation, TN=10,422, FN=1,908, TP=0, FP=0. Accuracy = 10,422 / 12,330 = 84.53%; positive-class recall = 0 / 1,908 = 0%. Positive precision is mathematically undefined because no positive predictions are made; software may conventionally report zero. These are arithmetic consequences of the observed full-dataset counts, not a fitted or evaluated classifier. A future baseline must be defined from training data and evaluated under the same protocol as candidate models.

Earlier exploration included the eventual test partition. The reserved test partition is not a pristine independent holdout. No new experiment or classifier training was performed for this slide. Class imbalance alone does not establish that resampling is necessary or that any specific algorithm will fail.

## Visible slide content

### Why Accuracy Alone Is Insufficient

![Observed target distribution and calculated always-no-purchase reference](../figures/slide_08_class_imbalance.svg)

*Purchase is the positive class.*

## Speaker notes — delivery script

The target distribution reveals an important challenge for this research: class imbalance.

Of the 12,330 sessions, 10,422 ended without a purchase, while only 1,908 resulted in a purchase. This corresponds to approximately 84.5 percent and 15.5 percent, respectively.

Consider a rule that always predicts no purchase. On the complete dataset, its calculated accuracy would be 84.5 percent, while missing every purchasing session. Its purchase recall would be zero.

These figures are calculated from the observed class counts, not from a trained model. It demonstrates why accuracy alone cannot establish effective purchase detection.

**Transition to Slide 09:** To evaluate that ability, we need metrics that explicitly account for the positive class.

### Delivery cues (not spoken)

- Point to the observed distribution first, then the hypothetical rule panel.
- Emphasize the contrast between accuracy and purchase recall.
- Estimated delivery: 50–65 seconds including pauses; confirm by personal rehearsal.
- Do not describe the arithmetic reference as a measured test score.

### Possible professor questions (preparation only)

| Question | Answer |
|---|---|
| Why is the dataset imbalanced? | The observed outcomes are unequal; the counts alone do not establish the cause. |
| Is 84.5% your model accuracy? | No. It is the calculated full-dataset accuracy of always predicting no purchase. |
| What is its purchase recall? | Zero, because all 1,908 positive observations would be missed. |
| Should you oversample immediately? | Not necessarily. Compare appropriate approaches within training-only validation; any resampling must occur inside training folds. |
| Is accuracy useless? | No. It is informative alongside metrics that capture minority-class detection. |

## Visual instructions

- Use the original SVG with proportional segments and explicit count and percentage labels.
- Separate observed distribution from the hypothetical rule using the lower panel.
- Preserve the established navy and muted green palette; do not rely on color alone.

## Review record

- Recomputed percentages from the documented counts; checked the total and rounding. The SVG segment widths use unrounded proportions.
- Checked the hypothetical confusion counts and zero recall; distinguished undefined precision from software conventions.
- Refined the speech to explicitly name purchase recall and distinguish the arithmetic reference from model evaluation.
- Confirmed continuity with Slide 07 and transition to Slide 09. Editorial read-through completed; personal rehearsal and projected visual inspection remain pending.
- No new experiments or implementation changes.

## Source references

- [Lesson 1 — Classification and imbalance](../../../docs/01_foundations/01_classification_and_imbalance.md)
- [Lesson 3 — Loading and validation](../../../docs/02_dataset_exploration/01_loading_and_validation.md)
- [Exploration implementation](../../../src/01_explore_dataset.py)
- [Phase 02 narrative](../Phase_02_Dataset_Understanding_Narrative.md)
