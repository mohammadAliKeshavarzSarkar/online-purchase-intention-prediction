# Phase 06 — Conclusion and Future Work: Master Speech

**Status:** Final speech review completed; ready for personal rehearsal. Projection pending.

**Spoken words:** 249. Estimated delivery: approximately 2–3 minutes including pauses. Headings are cues, not spoken text.

## Slide 21 — Current Progress

Looking back at the research so far, I have made progress in three areas.

First, the exploratory analysis helped me understand the dataset, particularly its class imbalance and the differences in shopping behavior.

Second, I identified a methodological concern: some features may contain information that is not available when a prediction is made.

Third, I established an initial data preparation workflow, including stratified partitioning and categorical encoding.

These are the foundations of the next modeling stage. I have not yet trained a classifier, so I cannot report predictive performance.

The remaining work follows directly from what this investigation has revealed.

## Slide 22 — Conclusion and Future Work

My next steps follow four stages.

First, I will define when the prediction should be made and verify which features are available at that point.

Second, I will complete the preprocessing pipeline, including numerical scaling where appropriate.

Third, I will establish a majority-class baseline and compare classifiers and feature subsets using cross-validation within the training set.

Finally, I will assess performance using accuracy, precision, recall and F1. This includes testing whether feature selection can reduce the number of inputs without sacrificing performance, as well as the planned PageValues comparison. I will reserve the test set for evaluating the selected approach, while acknowledging that those observations were explored earlier.

The main lesson from this research is that reliable prediction requires more than choosing a powerful algorithm. It requires understanding the data, questioning the features, and evaluating the model under appropriate conditions.

Thank you for your attention. I welcome your questions.

## Review notes

The final whole-presentation review explicitly returns to formal feature selection, distinct from the PageValues sensitivity comparison, as part of the proposed training-validation experiments.

Slide 21 summarizes the actual research contribution and its boundary; Slide 22 follows the four-stage roadmap and closes with a methodological takeaway. PageValues comparison and selection take place within training validation, not on the test partition. Earlier full-dataset exploration limits test independence. No classifier has been trained in the inspected implementation. No original figures or research data changed. Personal rehearsal remains pending.

## Slide references

- [Slide 21 — Current Progress](slides/Slide_21_Current_Progress.md)
- [Slide 22 — Conclusion and Future Work](slides/Slide_22_Conclusion_and_Future_Work.md)
