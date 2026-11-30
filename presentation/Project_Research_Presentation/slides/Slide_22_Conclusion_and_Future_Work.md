# Slide 22 — Conclusion and Future Work

**Phase:** 06 — Conclusion and Future Work  
**Status:** Scientific and editorial review completed; ready for rehearsal

## Full preparation notes

The current implementation ends at categorical encoding. Numerical scaling, Weekend integration, unified preprocessing and classifier training are pending. The following roadmap is proposed, not executed.

1. Define the intended prediction time and audit the provenance and availability of all inputs, especially PageValues. Session aggregates may not be available early in a session.
2. Integrate encoding, appropriate numerical scaling and Weekend. Fit all learned preprocessing inside each training validation fold.
3. Establish a majority-class baseline and compare candidate classifiers and feature subsets using matched stratified training folds. Fit feature selection within each training fold. Select models, feature subsets and thresholds without test-driven decisions.
4. Compare configurations with and without PageValues using matched validation protocols. A performance difference indicates sensitivity, not proof of leakage. Report accuracy, positive-class precision, recall and F1; optional ROC-AUC and precision-recall summaries should be defined before evaluation.
5. Evaluate the selected configuration on the reserved test partition. Earlier full-dataset exploration included eventual test rows; this is not a pristine independent test. Seek fresh independent data for stronger confirmation if available.

## Visible slide content

### From Understanding to Prediction

![Proposed research roadmap](../figures/slide_22_conclusion_and_future_work.svg)

## Speaker notes — delivery script

My next steps follow four stages.

First, I will define when the prediction should be made and verify which features are available at that point.

Second, I will complete the preprocessing pipeline, including numerical scaling where appropriate.

Third, I will establish a majority-class baseline and compare classifiers and feature subsets using cross-validation within the training set.

Finally, I will assess performance using accuracy, precision, recall and F1. This includes testing whether feature selection can reduce the number of inputs without sacrificing performance, as well as the planned PageValues comparison. I will reserve the test set for evaluating the selected approach, while acknowledging that those observations were explored earlier.

The main lesson from this research is that reliable prediction requires more than choosing a powerful algorithm. It requires understanding the data, questioning the features, and evaluating the model under appropriate conditions.

Thank you for your attention. I welcome your questions.

### Delivery cues

- Follow the four numbered stages; emphasize future tense.
- Pause before the final methodological message and deliver the thank-you without rushing.
- Estimated delivery: 65–85 seconds including pauses; confirm in personal rehearsal.

### Possible professor questions

| Question | Answer |
|---|---|
| Which classifier is best? | Unknown; none has been trained in the inspected implementation. |
| Does ablation prove leakage? | No; provenance and prediction-time availability must be established independently. |
| Why not use accuracy alone? | Class imbalance can conceal missed purchases; report complementary positive-class metrics. |
| Is the test partition independent of exploration? | No; earlier full-data exploration included its rows. Avoid further test-driven decisions and seek independent confirmation. |
| What is the contribution today? | Descriptive investigation and initial reproducible preparation, not validated predictive performance. |

## Visual instructions

Four equal sequential cards denote planned activities, not measured quantities. Navy and blue-gray match the existing visual style; green emphasizes the closing methodological message.

## Review record

Scientific review: checked current implementation, Lesson 13, Slides 09, 18 and 21. No new results or external literature claims. Editorial refinement: made prediction-time availability apply to all features, aligned metrics with Slide 09, added explicit prior test exposure to spoken closing, and clarified training-only validation. Read through the Slide 21 handoff and closing; checked SVG text and coordinates against its viewBox. Personal rehearsal and projection inspection remain pending. No roadmap or implementation changes.

### Final five-slide speech review

- Aligned the delivery with the four visible roadmap stages, specified the majority-class baseline and retained the earlier test exposure limitation. Ended with a research-specific methodological message instead of repeating Slide 21's current-progress disclaimer. The with/without comparison is governed by Slide 18's matched training-fold protocol; the test partition is reserved for final evaluation, not configuration selection.
- Checked continuity with the preceding slide and the original SVG source. No empirical results, figure assets or implementation files changed. Personal rehearsal and projection remain pending.

### Whole-presentation speech review

- Whole-presentation read-through: explicitly restored formal feature-selection experiments as a proposed research objective, beyond the PageValues sensitivity analysis. Kept the same four-stage roadmap and training-only validation boundary; no new experiment or performance claim.

## Source references

- [Implementation](../../../src/02_prepare_data.py)
- [Lesson 13](../../../docs/02_dataset_exploration/11_categorical_encoding.md)
- [Slide 09](Slide_09_Evaluation_Metrics.md)
- [Slide 18](Slide_18_Potential_Data_Leakage.md)
- [Slide 21](Slide_21_Current_Progress.md)
- [Phase 06 narrative](../Phase_06_Conclusion_and_Future_Work_Narrative.md)
