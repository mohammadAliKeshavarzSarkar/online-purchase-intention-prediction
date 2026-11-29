# Slide 09 — Evaluation Metrics

**Phase:** 02 — Understanding the Dataset  
**Status:** Scientific and editorial review completed; ready for rehearsal

## Full preparation notes

Purchase (Revenue=True) is positive. TP = correctly predicted purchase; FP = predicted purchase without actual purchase; FN = missed purchase; TN = correctly predicted non-purchase. Precision = TP/(TP+FP); recall = TP/(TP+FN); F1 = 2PR/(P+R) = 2TP/(2TP+FP+FN). The hypothetical counts TP=15, FP=10, FN=5 give P=0.60, R=0.75, F1=2/3. TN is unspecified, so accuracy cannot be calculated. This is an original teaching example consistent with Lesson 2, not project predictions.

F1 is threshold-dependent and ignores TN directly; it is not universally preferable. Future evaluation should report accuracy alongside positive-class precision, recall and F1, with additional metrics chosen for the research objective. Threshold and model selection must use training-only validation; fit learned preprocessing inside training folds. The reserved test partition was previously included in descriptive exploration; acknowledge this limitation. PageValues availability remains unresolved, not proven leakage. No classifier has been trained in the inspected implementation.

## Visible slide content

### Evaluating Purchase Detection

![Hypothetical precision, recall and F1 calculations](../figures/slide_09_evaluation_metrics.svg)

## Speaker notes — delivery script

To assess purchase detection, I will use precision, recall and F1 alongside accuracy.

Precision asks: among sessions predicted to result in a purchase, what proportion actually purchased? Recall asks: among all actual purchasing sessions, what proportion did we identify?

Consider a fictional example with fifteen correctly identified purchases, ten false alarms and five missed purchases. Precision is sixty percent, recall is seventy-five percent, and their harmonic mean, F1, is approximately sixty-seven percent.

These are teaching values, not measured project performance. F1 summarizes the balance between precision and recall, but does not capture every aspect of model quality.

**Transition to Phase 03:** With these evaluation concepts established, let me turn to the observed browsing patterns in the dataset.

### Delivery cues (not spoken)

- Contrast the denominators before explaining F1.
- Point to the hypothetical label; do not describe these numbers as results.
- Estimated delivery: 55–75 seconds including pauses; confirm personally.

### Possible professor questions (preparation only)

| Question | Answer |
|---|---|
| Why not accuracy alone? | The majority rule misses every purchase despite high calculated accuracy. |
| Why harmonic mean? | It penalizes a low value of either precision or recall. |
| Is F1 sufficient? | No; it omits TN directly and depends on the threshold. |
| What if no purchases are predicted? | Precision is undefined mathematically; document the software convention. |
| How choose a threshold? | Use training-only validation and a stated objective, not the final test scores. |

## Visual instructions

Use the three aligned metric cards; preserve the hypothetical label and distinguish percentages from measured results.

## Review record

- Recomputed all three illustrative metrics independently from the confusion counts; confirmed F1 rounds to 66.7%.
- Refined the spoken definitions to emphasize proportions and their distinct denominators.
- Checked SVG labels and relative figure reference; no measured performance is implied.
- Checked transition from Slide 08 and into exploratory analysis. Editorial read-through completed; personal rehearsal and projected appearance remain pending.

## Source references

- [Lesson 2](../../../docs/01_foundations/02_precision_recall_f1.md)
- [Lesson 1](../../../docs/01_foundations/01_classification_and_imbalance.md)
- [Preparation implementation](../../../src/02_prepare_data.py)
- [Slide 08](Slide_08_Class_Imbalance.md)
