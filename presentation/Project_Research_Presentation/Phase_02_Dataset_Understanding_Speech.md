# Phase 02 — Understanding the Dataset: Master Speech

**Status:** Consolidated reviewed scripts, ready for personal rehearsal.
**Estimated length:** 472 words; approximately 4–5 minutes including pauses. Total presentation duration remains unspecified.

## Slide 06 — Dataset Overview

For this research, I used the Online Shoppers Purchasing Intention Dataset from the UCI Machine Learning Repository.

I retrieved it programmatically in Python and inspected its dimensions, column names, target distribution and missing values.

The dataset contains 12,330 shopping sessions. As this diagram shows, I separate the seventeen input features, represented by X, from the target, represented by y. The target is Revenue, which indicates whether the session resulted in a purchase.

Together, these form a table with eighteen columns.

My initial checks found no missing values. That is a useful starting point, but it does not establish that all values are valid or that every feature is suitable for prediction.

I therefore examined what the input features actually represent.

## Slide 07 — Understanding Features

I organized the seventeen original inputs into three groups according to their meaning.

The first group contains ten numerical features, such as page counts, browsing durations and web analytics measures.

The second contains six categorical features, including visitor type, month and browser. Although some category labels are stored as integers, their numerical distances do not necessarily represent meaningful differences.

The final input is Weekend, which is already a binary indicator.

This distinction guides my preprocessing approach. Categorical features need an appropriate numerical representation, while the need for scaling numerical features depends on the classifier.

Revenue remains separate because it is the outcome we want to predict.

After understanding the inputs, I examined how frequently each target class occurs.

## Slide 08 — Class Imbalance

One of the first challenges I identified was the imbalance in the target variable.

As the chart shows, about 84.5 percent of sessions ended without a purchase, while only 15.5 percent ended with one.

Imagine predicting no purchase for every session. We would be correct in 10,422 out of 12,330 cases, giving us 84.5 percent accuracy. Yet we would miss all 1,908 purchasing sessions, so recall for the purchase class would be zero.

This is a calculated reference from the class distribution, not a result from a trained classifier.

High accuracy alone is therefore not enough. We also need to measure how well a model identifies purchasing sessions.

## Slide 09 — Evaluation Metrics

For that purpose, I will evaluate precision, recall and F1 alongside accuracy, treating purchase as the positive class.

Consider the hypothetical example on this slide. A classifier correctly identifies fifteen purchases, predicts ten additional purchases that do not occur, and misses five actual purchases.

Of the twenty-five sessions predicted to end in a purchase, fifteen actually ended in a purchase. That gives us sixty percent precision.

Of the twenty actual purchasing sessions, fifteen were identified. That gives us seventy-five percent recall.

F1 combines these two measures using their harmonic mean, giving approximately sixty-seven percent. It penalizes a low value of either measure.

These numbers are illustrative, not results from my project.

With the evaluation criteria established, I began exploring the actual behavior recorded in the dataset.

## Review and preparation notes

Final whole-presentation read-through included small language refinements on Slides 08–09; the numerical examples are unchanged.

Deep speech review of Slides 06–07 completed: clarified feature-target separation, null-check limitations, semantic feature grouping and model-dependent scaling. All four Phase 02 scripts have now received deep review.

Deep speech review of Slides 08–09 completed; clarified the majority-class reference, the hypothetical confusion counts and metric denominators. Scripts synchronized with the individual slides.

The narrative progresses from dataset structure to feature semantics, observed imbalance and planned evaluation. The majority-class reference uses full-dataset counts; Slide 09 is a fictional example, not measured performance. Earlier exploration included the eventual test partition; PageValues leakage remains unproven. No classifier has been trained in the inspected implementation. Personal rehearsal and projected visual checks remain pending.

- [Slide 06 — Dataset Overview](slides/Slide_06_Dataset_Overview.md)
- [Slide 07 — Understanding Features](slides/Slide_07_Understanding_Features.md)
- [Slide 08 — Class Imbalance](slides/Slide_08_Class_Imbalance.md)
- [Slide 09 — Evaluation Metrics](slides/Slide_09_Evaluation_Metrics.md)
